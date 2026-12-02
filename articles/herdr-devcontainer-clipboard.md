---
title: "Terminal.app から入った Dev Container で、Herdr や Codex のコピーが Mac に貼り付けられない"
emoji: "📋"
type: "tech"
topics: ["devcontainer", "macos", "ghostty", "terminal"]
published: false
---

## TL;DR

- Terminal.app から `devcontainer exec` で入った Dev Container で Herdr や Codex を使うと、コピーした文字が Mac に貼り付けられなかった。貼り付けると前の値が出る。コンテナに入らず Mac 上で直接使うと、普通にコピーできた。
- Ghostty から Dev Container に入ると、Herdr でも Codex でもコピーできた。
- 原因を切り分けるため、Herdr を介さずに OSC 52 という制御シーケンスを送って比べた。Terminal.app はコンテナの中から送っても Mac 上で直接送ってもクリップボードが変わらず、Ghostty ではどちらも変わった。
- 調べると、Mac 上の Herdr は `pbcopy` でクリップボードに書く。コンテナの中では使えるコピー手段がないので、OSC 52 でターミナルにコピーを頼む経路に回る（コードからの推定）。Terminal.app は OSC 52 を無視するので、コンテナの中からのコピーだけが届かない。OSC 52 を受け付けるほかのターミナルでも、Herdr は Ghostty と同じくコピーできるはず（未検証）。
- 手元では Dev Container を通したときだけ起きた。ただし原因は Dev Container そのものではない。Mac のクリップボードに直接書けない場所で動かしていることと、外側のターミナルが OSC 52 を無視することが重なると起きる。SSH 先でも起きるはず（未検証）。Codex のコピー経路は調べていない。

## 手元で起きたこと

Dev Container 内で Herdr を使っていたら、ペインの文字をドラッグで選択できるのに、Mac のエディタに貼り付けるとクリップボードに入っていた前の文字列が出てきました。macOS 標準の Terminal.app ではコピーできず、Ghostty に切り替えるとコピーできました。Terminal.app から入った Dev Container 内の Codex でも、同じようにコピーできませんでした。

| 項目 | 内容 |
| --- | --- |
| macOS | 27.0.1 |
| Terminal.app | 2.15 |
| Ghostty | 1.4.0 |
| devcontainer CLI | 0.91.0 |
| Herdr | 0.9.5 |
| Codex CLI | 0.172.0 |
| コンテナへの入り方 | `devcontainer exec --workspace-folder . bash` |
| コンテナのイメージ | `mcr.microsoft.com/devcontainers/base:bookworm` |

Dev Container が関係するかを確かめるため、コンテナを使わず、Terminal.app 上で直接 Herdr と Codex を使いました。どちらも普通にコピーできました。続けて、同じ Terminal.app で `devcontainer exec --workspace-folder . bash` を実行してコンテナに入りました。そこで Herdr と Codex を使うと、どちらもコピーできなくなりました。手元では、Dev Container を通したときだけ起きる現象でした。

| Herdr や Codex を動かす場所 | Terminal.app | Ghostty |
| --- | --- | --- |
| Mac 上で直接 | コピーできた | 試していない |
| Dev Container の中 | コピーできない | コピーできた |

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

Terminal.app は、コンテナを通さずに Mac 上で直接送った OSC 52 も無視しました。OSC 52 を止めていたのは、Dev Container の通り道ではなく Terminal.app です。Ghostty はどちらも受け付け、Herdr のドラッグコピーでも Mac に貼り付けられました。

同じ確認で、コンテナの中の環境変数も見ました。`DISPLAY`・`WAYLAND_DISPLAY`・`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` は、どれも設定されていませんでした。

## 調べてわかった理由

### コンテナの中の Herdr は OSC 52 でコピーを頼む

[Herdr 0.9.5 のコピー処理](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L337-L379)を読むと、まず OS のコピー機能で書き込み、それが失敗したときだけ OSC 52 でターミナルにコピーを頼む作りでした。ただし、リモートらしい環境では OS のコピー機能を飛ばし、最初から OSC 52 を使います。判定に使うのは、`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` のどれかが設定されていることと、WSL の上で動いていることです。これを読んだあと、Terminal.app から入ったコンテナの中で `VSCODE_IPC_HOOK_CLI` を設定した別セッションを作りました。OSC 52 を使う経路に固定して、ドラッグコピーを試すためです。この場合もコピーできませんでした。

OS のコピー機能の中身も読みました。[Linux 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/linux.rs)は、`WAYLAND_DISPLAY` があれば `wl-copy` を、`DISPLAY` があれば `xclip` か `xsel` を使います。[macOS 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/macos.rs)は `pbcopy` を使います。手元のコンテナにはどちらの変数もなかったので、コードどおりなら、OS のコピー機能は失敗して OSC 52 へ回ります。そのため、コピーできるかどうかは、外側のターミナルが OSC 52 を受け付けるかで決まります。

VS Code からは開いていません。VS Code の統合ターミナルでは `VSCODE_IPC_HOOK_CLI` が設定されるはずなので、Herdr は最初から OSC 52 を使う経路になるはずです。この場合の外側のターミナルは VS Code の統合ターミナルなので、コピーできるかは統合ターミナルの OSC 52 対応で決まります（未検証）。

### Terminal.app は OSC 52 を無視する

上の比較で見た Terminal.app の挙動を調べました。OSC 52 を `pbcopy` に中継するツール（[osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty)、[CliPTY](https://codeberg.org/torakoya/clipty)）は、Terminal.app が OSC 52 に対応していないことを前提にしていました。同じ症状の報告も、Terminal.app のものが見つかりました。

- [jcode #505](https://github.com/1jehuang/jcode/issues/505)：Terminal.app でドラッグ選択するとコピー済みと表示されるものの、クリップボードは変わらないという報告。報告者は、その環境の Terminal.app が OSC 52 を受け付けなかったと説明している。
- [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664)：Terminal.app で `/copy` を実行した後にクリップボードが更新されない事例。

一方、Ghostty は [`clipboard-write` 設定](https://ghostty.org/docs/config/reference#clipboard-write)の既定で OSC 52 の書き込みを許可しています。上の比較の結果とも合います。

## Dev Container 特有の現象か

「手元で起きたこと」で見たとおり、手元の Terminal.app でコピーできなくなるのは、Dev Container を通したときだけでした。この違いは、上で調べたコピーの経路で説明できます。コードどおりなら、Mac 上で直接動く Herdr は [macOS 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/macos.rs)の OS のコピー機能（`pbcopy`）でクリップボードに書くので、ターミナルが OSC 52 を受け付けるかに左右されません。コンテナの中では OS のコピー機能が使えず、OSC 52 に頼るので、OSC 52 を無視する Terminal.app ではコピーが届きません。つまり、原因は Dev Container そのものではありません。起きるのは次の 2 つが重なったときです。

- Mac のクリップボードに直接書けない場所（手元では Dev Container）で動かしている
- 外側のターミナルが OSC 52 を無視する（手元では Terminal.app）

SSH 先で動かす場合も、1 つ目の条件に当てはまるので、同じことが起きるはずです（試していません）。[Herdr #2399](https://github.com/herdrdev/herdr/issues/2399) でもメンテナーが、SSH や WSL ではネイティブのクリップボードがリモート側のものなので、ホストへのコピーには外側のターミナルの OSC 52 対応が要ると説明しています。

#2399 には、SSH と WSL を使わないローカルの macOS で再現したという報告もあります（Herdr 0.8.0 と Warp の組み合わせ）。報告者は、Warp に OSC 52 を直接送るとコピーできたことを確かめています。ターミナルが OSC 52 を無視する今回とは、原因が異なります。

Codex も、Terminal.app ではコンテナに入ったときだけコピーできなくなり、Ghostty から入ったコンテナではコピーできました。Herdr と同じ結果なので、Herdr だけで起きる現象ではないと考えています。Codex のコピー経路は調べていないので、原因が同じかは確かめていません。

## 回避策

手元では、Ghostty に切り替えると、Herdr と Codex のコピーが効くようになりました。Herdr はコードどおりなら、OSC 52 を受け付けるターミナルであれば同じように解決するはずです（Ghostty 以外は試していません。Codex は経路を調べていません）。Terminal.app のまま使うなら、OSC 52 を `pbcopy` へ中継する osc52pty や CliPTY を挟む方法もあります。こちらは試していません。
