---
title: "Dev Container 内の Herdr でコピーできないのは、Terminal.app が OSC 52 を無視するから"
emoji: "📋"
type: "tech"
topics: ["devcontainer", "macos", "ghostty", "terminal"]
published: false
---

## TL;DR

- 症状は、Dev Container 内の Herdr でペインの文字を選択してコピーしても、Mac のクリップボードが更新されないこと。貼り付けると前の値が出る。Dev Container 内の Codex でも同じ症状が出た。
- Dev Container 特有の現象ではない。Mac のクリップボードに直接書けない場所で Herdr を動かし、外側のターミナルが OSC 52 を無視すると起きる。Dev Container はその一例で、SSH 先でも同じ条件になる。
- コンテナの中からは Mac のクリップボードを直接操作できないので、Herdr のコピーは OSC 52 でターミナルへ頼む経路になる。
- Terminal.app は OSC 52 を無視する。Herdr を使わずにコンテナのシェルから直接 OSC 52 を送っても、クリップボードは変わらなかった。
- 回避策は、OSC 52 を受け付けるターミナルに切り替えること。Ghostty に切り替えると、Herdr のドラッグコピーで Mac に貼り付けられた。Terminal.app のまま使うなら、OSC 52 を `pbcopy` へ中継するツールを挟む方法もある（未検証）。

## 症状

Dev Container 内で Herdr を使っていたら、ペインの文字をドラッグで選択できるのに、Mac のエディタに貼り付けるとクリップボードに入っていた前の文字列が出てきました。macOS 標準の Terminal.app ではコピーできず、Ghostty に切り替えるとコピーできました。Dev Container 内の Codex でも同じようにコピーできない症状を確認しました。

| 項目 | 内容 |
| --- | --- |
| Herdr | 0.9.5 |
| コンテナへの入り方 | `devcontainer exec --workspace-folder . bash` |
| コピーできなかったターミナル | Terminal.app |
| コピーできたターミナル | Ghostty |

## Terminal.app で、Herdr の外と中からコピーを試す

[OSC 52](https://ghostty.org/docs/vt/osc/52) は、ターミナル内のプログラムが外側のターミナルにクリップボードの更新を頼むための制御シーケンスです。ターミナルが受け付ければ、次のコマンドで手元のクリップボードが `herdr-test` に置き換わります。

```sh
printf '\033]52;c;%s\007' "$(printf %s herdr-test | base64)"
```

実行前に、クリップボードの中身を `herdr-test` 以外にしておきます。

Terminal.app からコンテナに入り、Herdr の外と中で試した結果は次のとおりです。

| 試した操作 | 結果 |
| --- | --- |
| Herdr を起動せず、コンテナのシェルで上のコマンドを実行する | 貼り付けると前の値が出た |
| Herdr のペイン内の文字をドラッグしてマウスを離す | 文字は選択できた。貼り付けると前の値が出た |
| Herdr のコピーモードで範囲を選び、`y` でコピーする | 貼り付けると前の値が出た |
| Herdr のペイン内で、別の文字列を OSC 52 で直接送る | 貼り付けると、テスト用にコピーしてあったコマンド全文が出た |
| Shift を押しながらドラッグする | Herdr の自動コピー処理が動き、回避策にはならなかった |

Herdr を使わずに送った OSC 52 も効いていないので、Herdr の問題ではありません。同じ `devcontainer exec` の経路でも、Ghostty ではコピーできます（後述）。そのため、OSC 52 は Terminal.app まで届いたうえで無視されています。

## Herdr がコピーに使う経路

[Herdr 0.9.5 のコピー処理](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L337-L379)は、まず OS のコピー機能で書き込みます。それが失敗したときだけ、OSC 52 でターミナルにコピーを頼みます。ただし、リモートらしい環境では OS のコピー機能を飛ばし、最初から OSC 52 を使います。判定に使うのは、`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` のどれかが設定されていることと、WSL の上で動いていることです。

Herdr 0.9.5 は `VSCODE_IPC_HOOK_CLI` が設定されていると OSC 52 を優先するので、この変数を設定した別セッションでも試しました。そこでもドラッグコピーは失敗しました。

Linux 版の OS のコピー機能は、`WAYLAND_DISPLAY` があれば `wl-copy` を、`DISPLAY` があれば `xclip` か `xsel` を使います。Dev Container には通常どちらの変数もないので、OS のコピー機能は失敗し、OSC 52 へ回ります。そのため、外側のターミナルが OSC 52 を受け付けるかどうかで結果が決まります。X11 を転送するなどして `xclip` などが成功すると、OSC 52 は送られません。この場合、コピーが Mac に届くかは、転送先の X サーバーがクリップボードを同期するかで決まります。

## Dev Container 特有の現象か

Dev Container 特有の現象ではありません。起きる条件は、次の 2 つが重なることです。

- Herdr が、Mac のクリップボードに直接書けない場所で動いている
- 外側のターミナルが OSC 52 を無視する

Dev Container は 1 つ目の条件を満たす場所の一例です。Herdr を動かす場所ごとに、コピーの経路と Terminal.app での結果をまとめると次のようになります。

| Herdr を動かす場所 | コピーの経路 | Terminal.app でコピーできないか |
| --- | --- | --- |
| Dev Container の中 | OS のコピー機能が失敗し、OSC 52 に回る | できない（実測） |
| SSH 先 | 最初から OSC 52 を使う | コードの上では同じ理由でできない（未検証） |
| Mac 上で直接 | `pbcopy` で書き込む | コードの上ではコピーできる（未検証） |

Mac 上で直接動かす場合も、問題が出ないとは言い切れません。[Herdr #2399](https://github.com/herdrdev/herdr/issues/2399) には、SSH と WSL を使わないローカルの macOS で再現したという報告があります（Herdr 0.8.0、Warp）。この報告の原因は、この記事の経路とは別の可能性があります。

同じ理由で、Herdr 特有の現象でもありません。Dev Container 内の Codex でも同じ症状が出ており、Herdr を使わずに送った OSC 52 も Terminal.app では効きませんでした。

## Ghostty でコピーできるのは OSC 52 を受け付けるから

Ghostty は、[`clipboard-write` 設定](https://ghostty.org/docs/config/reference#clipboard-write)の既定で OSC 52 の書き込みを許可しています。Ghostty からコンテナに入ると、Herdr のドラッグコピーで Mac のクリップボードが更新されました。

Terminal.app で失敗し Ghostty で成功したのは、この OSC 52 の扱いの違いによるものです。Terminal.app が OSC 52 を無視することは、OSC 52 を `pbcopy` に中継するツール（[osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty)、[CliPTY](https://codeberg.org/torakoya/clipty)）も前提にしています。

## 似た報告

- [jcode #505](https://github.com/1jehuang/jcode/issues/505)：Terminal.app でドラッグ選択するとコピー済みと表示されるものの、クリップボードは変わらないという報告。報告者は、その環境の Terminal.app が OSC 52 を受け付けなかったと説明している。
- [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664)：Terminal.app で `/copy` を実行した後にクリップボードが更新されない事例。
- [Herdr #2399](https://github.com/herdrdev/herdr/issues/2399)：コピー後に前の内容が貼り付く事例。メンテナーによると、OSC 52 は一方向なので、手元のクリップボードが実際に更新されたかを Herdr 側では確認できない。
