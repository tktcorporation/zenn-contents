---
title: "Dev Container 内の Herdr でコピーできないのは、Terminal.app が OSC 52 を無視するから"
emoji: "📋"
type: "tech"
topics: ["devcontainer", "macos", "ghostty", "terminal"]
published: false
---

## TL;DR

- Terminal.app から入った Dev Container で Herdr を使うと、ペインの文字をコピーしても Mac のクリップボードが更新されなかった。Ghostty から入るとコピーできた。
- Herdr を介さずに OSC 52 という制御シーケンスを送って比べた。Terminal.app では、コンテナの中から送っても Mac 上で直接送ってもクリップボードが変わらなかった。Ghostty ではどちらも変わった。
- 調べると、コンテナの中の Herdr は Mac のクリップボードに直接書けないので、OSC 52 でターミナルにコピーを頼む作りだった。コンテナには `DISPLAY` などの変数がなく、OS のコピー機能は使えない。
- そのため、Dev Container 特有の現象ではないと考えている。Mac のクリップボードに直接書けない場所で動かし、外側のターミナルが OSC 52 を無視すると起きるはず。Herdr で確かめたのは Dev Container だけで、SSH 先も同じ条件になるというのはコードからの推定。
- 手元では、Ghostty に切り替えるとコピーできた。OSC 52 を受け付けるほかのターミナルでも同じはず（未検証）。

## 手元で起きたこと

Dev Container 内で Herdr を使っていたら、ペインの文字をドラッグで選択できるのに、Mac のエディタに貼り付けるとクリップボードに入っていた前の文字列が出てきました。macOS 標準の Terminal.app ではコピーできず、Ghostty に切り替えるとコピーできました。Terminal.app から入った Dev Container 内の Codex でも、同じようにコピーできませんでした。

| 項目 | 内容 |
| --- | --- |
| macOS | 27.0.1 |
| Terminal.app | 2.15 |
| Ghostty | 1.4.0 |
| devcontainer CLI | 0.91.0 |
| Herdr | 0.9.5 |
| コンテナへの入り方 | `devcontainer exec --workspace-folder . bash` |
| コピーできなかったターミナル | Terminal.app |
| コピーできたターミナル | Ghostty |

## Terminal.app で、Herdr の外と中からコピーを試した

Herdr の問題か、ターミナルの問題かを切り分けるため、[OSC 52](https://ghostty.org/docs/vt/osc/52) を自分で送ってみました。OSC 52 は、ターミナル内のプログラムが外側のターミナルにクリップボードの更新を頼むための制御シーケンスです。ターミナルが受け付ければ、次のコマンドで手元のクリップボードが `herdr-test` に置き換わります。

```sh
printf '\033]52;c;%s\007' "$(printf %s herdr-test | base64)"
```

実行前に、クリップボードの中身を `herdr-test` 以外にしておきます。Terminal.app からコンテナに入り、Herdr の外と中で試した結果は次のとおりです。

| 試した操作 | 結果 |
| --- | --- |
| Herdr を起動せず、コンテナのシェルで上のコマンドを実行する | 貼り付けると前の値が出た |
| Herdr のペイン内の文字をドラッグしてマウスを離す | 文字は選択できた。貼り付けると前の値が出た |
| Herdr のコピーモードで範囲を選び、`y` でコピーする | 貼り付けると前の値が出た |
| Herdr のペイン内で、別の文字列を OSC 52 で直接送る | 貼り付けると前の値（テスト用にコピーしてあったコマンド全文）が出た |
| Shift を押しながらドラッグする | Herdr の自動コピー処理が動いた。貼り付けると前の値が出た |

Herdr を使わずに送った OSC 52 も効かなかったので、Herdr ではなく、OSC 52 の通り道かターミナルで止まっていると考えました。

## Terminal.app と Ghostty で、OSC 52 だけを比べた

そこで、Herdr を使わずに、OSC 52 だけを 2 つのターミナルで比べました。クリップボードを `before` にしてから OSC 52 を送り、`pbpaste` でクリップボードの中身を読みます。コンテナの中から `devcontainer exec` で送る場合と、Mac 上で直接送る場合の両方を試しました。Mac 上で直接送るときは、区別できるように `herdr-test` の代わりに `host-test` を送りました。

| OSC 52 を送った場所 | Terminal.app | Ghostty |
| --- | --- | --- |
| コンテナの中 | `before` のまま | `herdr-test` に変わった |
| Mac 上で直接 | `before` のまま | `host-test` に変わった |

Terminal.app は、コンテナを通さずに Mac 上で直接送った OSC 52 も無視しました。止まっていたのは Dev Container の通り道ではなく、Terminal.app です。Ghostty はどちらも受け付け、Herdr のドラッグコピーでも Mac に貼り付けられました。

同じ確認で、コンテナの中の環境変数も見ました。`DISPLAY`・`WAYLAND_DISPLAY`・`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` は、どれも設定されていませんでした。

## 調べてわかった理由

### コンテナの中の Herdr は OSC 52 でコピーを頼む

[Herdr 0.9.5 のコピー処理](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L337-L379)を読むと、まず OS のコピー機能で書き込み、それが失敗したときだけ OSC 52 でターミナルにコピーを頼む作りでした。ただし、リモートらしい環境では OS のコピー機能を飛ばし、最初から OSC 52 を使います。判定に使うのは、`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` のどれかが設定されていることと、WSL の上で動いていることです。これを読んだあと、`VSCODE_IPC_HOOK_CLI` を設定した別セッションを作り、OSC 52 を使う経路に固定してドラッグコピーを試しました。この場合もコピーできませんでした。

OS のコピー機能の中身も読みました。[Linux 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/linux.rs)は、`WAYLAND_DISPLAY` があれば `wl-copy` を、`DISPLAY` があれば `xclip` か `xsel` を使います。[macOS 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/macos.rs)は `pbcopy` を使います。手元のコンテナにはどちらの変数もなかったので、コードどおりなら、OS のコピー機能は失敗して OSC 52 へ回ります。そのため、コピーできるかどうかは、外側のターミナルが OSC 52 を受け付けるかで決まります。

VS Code からは開いていません。ただ、VS Code から開くと `VSCODE_IPC_HOOK_CLI` が設定され、最初から OSC 52 を使う経路になります。この変数を手で設定したセッションでもコピーできなかったので、VS Code から開いても同じ結果になるはずです。

### Terminal.app は OSC 52 を無視する

手元では、Mac 上で直接送った OSC 52 も Terminal.app では効きませんでした。調べると、Terminal.app が OSC 52 に対応していないことは、OSC 52 を `pbcopy` に中継するツール（[osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty)、[CliPTY](https://codeberg.org/torakoya/clipty)）も前提にしていました。同じ症状の報告も、Terminal.app のものが見つかりました。

- [jcode #505](https://github.com/1jehuang/jcode/issues/505)：Terminal.app でドラッグ選択するとコピー済みと表示されるものの、クリップボードは変わらないという報告。報告者は、その環境の Terminal.app が OSC 52 を受け付けなかったと説明している。
- [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664)：Terminal.app で `/copy` を実行した後にクリップボードが更新されない事例。

一方、Ghostty は [`clipboard-write` 設定](https://ghostty.org/docs/config/reference#clipboard-write)の既定で OSC 52 の書き込みを許可しています。手元の比較でも、Ghostty は OSC 52 を受け付けていました。

## Dev Container 特有の現象か

Herdr で確かめたのは Dev Container だけです。ただ、上の理由から、Dev Container に限らず起きると考えています。起きる条件は、次の 2 つが重なることです。

- Herdr が、Mac のクリップボードに直接書けない場所で動いている
- 外側のターミナルが OSC 52 を無視する

Herdr を動かす場所ごとに、コピーの経路と Terminal.app での結果をまとめると次のようになります。

| Herdr を動かす場所 | コピーの経路 | Terminal.app での結果 |
| --- | --- | --- |
| Dev Container の中 | OS のコピー機能が失敗し、OSC 52 に回る（経路はコードから、変数がないことは手元で確認）。VS Code から開いた場合は最初から OSC 52（コードから、未検証） | コピーできない（手元で確認） |
| SSH 先 | 最初から OSC 52 を使う（コードからの推定） | コピーできない（コードからの推定、未検証） |
| Mac 上で直接 | `pbcopy` で書き込む（コードからの推定） | コピーできる（コードからの推定、未検証） |

SSH 先については、[Herdr #2399](https://github.com/herdrdev/herdr/issues/2399) でメンテナーも同じ説明をしています。SSH や WSL ではネイティブのクリップボードがリモート側のものなので、ホストへのコピーには外側のターミナルの OSC 52 対応が要る、という説明です。また、OSC 52 は一方向なので、手元のクリップボードの更新を Herdr 側では確かめられないとも書いています。

Mac 上で直接動かす場合も、問題が出ないとは言い切れません。#2399 には、ローカルの macOS で再現したという報告があります。SSH と WSL は使っておらず、Herdr 0.8.0 と Warp の組み合わせです。報告者はログから、クリップボードの処理そのものが動いていないと推測しています。そのため、この記事の経路（OSC 52 が無視される）とは、原因が異なる見込みです。

Herdr 特有の現象でもありません。手元では、Herdr を使わずに送った OSC 52 も Terminal.app では効きませんでした。Terminal.app から入った Dev Container 内の Codex でも同じ症状が出ています（Codex のコピー経路は調べていません）。

## 回避策

手元では、Ghostty に切り替えることでコピーできるようになりました。OSC 52 を受け付けるターミナルであれば、同じように解決するはずです（Ghostty 以外は試していません）。Terminal.app のまま使うなら、OSC 52 を `pbcopy` へ中継する osc52pty や CliPTY を挟む方法もあります。こちらは試していません。
