---
title: "Dev Container を使うと Herdr や Codex でコピーができない"
emoji: "📋"
type: "tech"
topics: ["devcontainer", "macos", "ghostty", "terminal"]
published: false
---

## TL;DR

- Terminal.app から `devcontainer exec` で Dev Container に入り、Herdr や Codex でコピーすると、文字が Mac のクリップボードに入らなかった。貼り付けると前の値が出る。コンテナに入らず Mac 上で直接使うと、普通にコピーできた。
- Ghostty から Dev Container に入ると、Herdr でも Codex でもコピーできた。
- 原因は、Terminal.app が OSC 52（ターミナルにクリップボードの更新を頼む制御シーケンス）を受け付けないことだった。

## 手元で起きたこと

[Herdr](https://github.com/herdrdev/herdr) は、コーディングエージェントをペインに分けて動かすターミナルのツールです。Dev Container 内で Herdr を使っていたら、ペインの文字をドラッグで選択できるのに、Mac のエディタに貼り付けるとクリップボードに入っていた前の文字列が出てきました。macOS 標準の Terminal.app ではコピーできず、Ghostty に切り替えるとコピーできました。Terminal.app から入った Dev Container 内の Codex でも、同じようにコピーできませんでした。Codex では文字をドラッグで選び、Cmd+C でコピーしようとしましたが、ドラッグしただけでも Cmd+C を押してもクリップボードに入りませんでした。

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

## Terminal.app から入ったコンテナで、Herdr のコピー方法を一通り試した

Terminal.app から入ったコンテナで、Herdr のコピー方法を 4 通り試しました。3 行目の OSC 52 は、ターミナル内のプログラムが外側のターミナルにクリップボードの更新を頼むための制御シーケンスです（詳しくは次の節）。

| 試した操作 | 結果 |
| --- | --- |
| Herdr のペイン内の文字をドラッグしてマウスを離す | 文字は選択できた。貼り付けると前の値が出た |
| Herdr のコピーモードで範囲を選び、`y` でコピーする | 貼り付けると前の値が出た |
| Herdr のペイン内で、OSC 52 を送るコマンドを実行する | 貼り付けると前の値（コマンドを貼り付けるためにコピーしていた、コマンドの全文）が出た |
| Shift を押しながらドラッグする | コピーしたことを示す表示（Copied のようなメッセージ）が出た。貼り付けると前の値が出た |

どの方法でもコピーできませんでした。

## Terminal.app と Ghostty で、OSC 52 だけを比べた

Herdr の問題か、ターミナルの問題かを切り分けるため、Herdr を使わずに、[OSC 52](https://ghostty.org/docs/vt/osc/52) だけを 2 つのターミナルで比べました。ターミナルが OSC 52 を受け付ければ、次のコマンドで手元のクリップボードが `herdr-test` に置き換わります。

```sh
printf '\033]52;c;%s\007' "$(printf %s herdr-test | base64)"
```

クリップボードを `before` にしてからこのコマンドを実行し、Mac 側で `pbpaste` を実行してクリップボードの中身を読みます。コンテナの中から `devcontainer exec` で送る場合と、Mac 上で直接送る場合の両方を試しました。Mac 上で直接送るときは、区別できるように `herdr-test` の代わりに `host-test` を送りました。

| OSC 52 を送った場所 | Terminal.app | Ghostty |
| --- | --- | --- |
| コンテナの中 | `before` のまま | `herdr-test` に変わった |
| Mac 上で直接 | `before` のまま | `host-test` に変わった |

Terminal.app は、コンテナを通さずに Mac 上で直接送った OSC 52 も無視しました。OSC 52 を止めていたのは、`devcontainer exec` の経路ではなく Terminal.app です。Ghostty はどちらも受け付けました。

## 調べてわかった理由

### コンテナの中の Herdr は OSC 52 でコピーを頼む

[Herdr 0.9.5 のコピー処理](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L337-L379)を読むと、まず OS のコピー機能で書き込み、それが失敗したときだけ OSC 52 でターミナルにコピーを頼む作りでした。ただし、リモートらしい環境では OS のコピー機能を飛ばし、最初から OSC 52 を使います。判定に使うのは、`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` のどれかが設定されていることと、WSL の上で動いていることです。

OS のコピー機能の中身も読みました。[Linux 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/linux.rs)は、`WAYLAND_DISPLAY` があれば `wl-copy` を、`DISPLAY` があれば `xclip` か `xsel` を使います。[macOS 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/macos.rs)は `pbcopy` を使います。

手元のコンテナで環境変数を確かめました。`DISPLAY` と `WAYLAND_DISPLAY` はなく、OSC 52 を優先する判定に使う 3 つの変数もありませんでした。コードどおりなら、OS のコピー機能は失敗して OSC 52 へ回ります。つまり、コピーできるかどうかは、外側のターミナルが OSC 52 を受け付けるかで決まります。

念のため、Terminal.app から入ったコンテナの中で `VSCODE_IPC_HOOK_CLI` を設定した別セッションも作り、OSC 52 を優先する経路に固定してドラッグコピーを試しました。この場合もコピーできませんでした。

VS Code から開いた場合は試していません。VS Code の統合ターミナルでは `VSCODE_IPC_HOOK_CLI` が設定されるはずなので、Herdr は最初から OSC 52 を使う経路になるはずです。そのため、コピーできるかは統合ターミナルの OSC 52 対応で決まるはずです。

### Terminal.app は OSC 52 を無視する

Terminal.app が OSC 52 に対応していないことは、ほかのツールでも前提になっていました。OSC 52 を `pbcopy` に中継するツール（[osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty)、[CliPTY](https://codeberg.org/torakoya/clipty)）は、まさにこれを補うためのものです。同じ症状の報告も、Terminal.app のものが見つかりました。

- [jcode #505](https://github.com/1jehuang/jcode/issues/505)：Terminal.app でドラッグ選択するとコピー済みと表示されるものの、クリップボードは変わらないという報告。報告者は、その環境の Terminal.app が OSC 52 を受け付けなかったと説明している。
- [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664)：Terminal.app で `/copy` を実行した後にクリップボードが更新されない事例。

一方、Ghostty は [`clipboard-write` 設定](https://ghostty.org/docs/config/reference#clipboard-write)の既定で OSC 52 の書き込みを許可しています。上の比較の結果とも合います。

## Dev Container 特有の現象か

「手元で起きたこと」で見たとおり、Terminal.app でコピーできなくなるのは、Dev Container を通したときだけでした。

この違いは、上で調べたコピーの経路で説明できます。コードどおりなら、Mac 上で直接動く Herdr は [macOS 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/macos.rs)の OS のコピー機能（`pbcopy`）でクリップボードに書くので、ターミナルが OSC 52 を受け付けるかに左右されません。コンテナの中では OS のコピー機能が使えず、OSC 52 に頼るので、OSC 52 を無視する Terminal.app ではコピーが届きません。

つまり、原因は Dev Container そのものではありません。起きるのは次の 2 つが重なったときです。

- Mac のクリップボードに直接書けない場所（手元では Dev Container）で動かしている
- 外側のターミナルが OSC 52 を無視する（手元では Terminal.app）

SSH 先で動かす場合も、1 つ目の条件に当てはまるので、同じことが起きるはずです（試していません）。[Herdr #2399](https://github.com/herdrdev/herdr/issues/2399) でもメンテナーが、SSH や WSL ではネイティブのクリップボードがリモート側のものなので、ホストへのコピーには外側のターミナルの OSC 52 対応が要ると説明しています。

なお #2399 には、ローカルの macOS で Herdr のコピーが効かなかったという報告があります。コンテナと SSH は使っておらず、Herdr 0.8.0 と Warp の組み合わせです。ただし報告者は、Warp に OSC 52 を直接送るとコピーできたことを確かめています。Warp は OSC 52 を受け付けていたので、上の 2 条件には当てはまらず、原因は別です。

Codex も、Terminal.app ではコンテナに入ったときだけコピーできなくなり、Ghostty から入ったコンテナではコピーできました。Herdr と同じ結果なので、Herdr だけで起きる現象ではないと考えています。Codex のコピー経路は調べていないので、原因が同じかは確かめていません。

## 回避策: OSC 52 を受け付けるターミナルを使う

手元では、Ghostty に切り替えると、Herdr と Codex のコピーが効くようになりました。Herdr は、コードどおりなら OSC 52 を受け付けるほかのターミナルでも同じように解決するはずです。ただし、Ghostty 以外は試しておらず、Codex はコピーの経路を調べていません。Terminal.app のまま使うなら、OSC 52 を `pbcopy` へ中継する osc52pty や CliPTY を挟む方法もあります。こちらは試していません。
