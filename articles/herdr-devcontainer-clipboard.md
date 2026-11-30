---
title: "Dev Container 内の Herdr でコピーできないのは、Terminal.app が OSC 52 を受け付けないから"
emoji: "📋"
type: "tech"
topics: ["devcontainer", "macos", "ghostty", "terminal"]
published: false
---

## TL;DR

- 症状は、Dev Container 内の Herdr でペインの文字を選択してコピーしても、Mac のクリップボードが更新されないこと。貼り付けると前の値が出る。Codex でも同じ症状が出た。
- 原因は、Dev Container と Terminal.app の組み合わせ。コンテナの中からは Mac のクリップボードを直接操作できないので、Herdr は OSC 52 でターミナルにコピーを頼む。Terminal.app はこの依頼を受け付けないとする報告が複数ある。
- Dev Container だけが原因ではない。Mac 上で直接 Herdr を動かすなら、Herdr は `pbcopy` などの OS のコピー機能を先に使うので、ターミナルに関係なくコピーできる。逆に SSH 先で動かす場合は、Dev Container と同じく OSC 52 頼みになる。
- 回避策は、OSC 52 を受け付けるターミナルに切り替えること。Ghostty に切り替えるとコピーできた。

## 症状

Dev Container 内で Herdr を使っていたら、ペインの文字をドラッグで選択できるのに、Mac のエディタに貼り付けるとクリップボードに入っていた前の文字列が出てきました。macOS 標準の Terminal.app ではコピーできず、Ghostty に切り替えるとコピーできました。Codex でも同じようにコピーできない症状を確認しました。

## Herdr の外と中でコピーを試す

Dev Container のシェルで Herdr を開く前に、短い ASCII 文字列を OSC 52 で送ってみました。OSC 52 は、ターミナル内のプログラムが外側のターミナルにクリップボードの更新を頼むために使える制御シーケンスです。次のコマンドが通ると、手元のクリップボードが `herdr-test` に置き換わります。 [Ghostty の OSC 52 リファレンス](https://ghostty.org/docs/vt/osc/52)

```sh
printf '\033]52;c;%s\007' "$(printf %s herdr-test | base64)"
```

切り分けに使ったターミナルでは、Herdr の外から送ると `herdr-test` を貼り付けられました。Herdr を開いてからは、次の操作でクリップボードが更新されませんでした。

| 試した操作 | 結果 |
| --- | --- |
| ペイン内の文字をドラッグしてマウスを離す | 文字は選択できた。貼り付けると前の値が出た |
| コピーモードで範囲を選び、`y` でコピーする | 貼り付けると前の値が出た |
| Herdr のペイン内で、別の文字列を OSC 52 で直接送る | 貼り付けると、テスト用にコピーしてあったコマンド全文が出た |
| Shift を押しながらドラッグする | Herdr の自動コピー処理が動き、回避策にはならなかった |

Herdr 0.9.5 は `VSCODE_IPC_HOOK_CLI` が設定されていると OSC 52 を優先するので、この変数を設定した別セッションでも試しました。そこでもドラッグコピーは失敗しました。 [Herdr 0.9.5 のクリップボード実装](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L314-L350)

## Herdr がコピーに使う経路

Herdr 0.9.5 のコピー処理は、まず OS のコピー機能（macOS なら `pbcopy`）で書き込みます。それが失敗したときだけ、OSC 52 でターミナルにコピーを頼みます。ただし、リモートらしい環境では OS のコピー機能を飛ばし、最初から OSC 52 を使います。判定に使うのは、`SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` のどれかが設定されていることと、WSL の上で動いていることです。

Dev Container の中は Linux なので `pbcopy` がありません。コンテナ内のコピー機能が動いても、書き込み先は Mac のクリップボードではありません。そのため、どちらの順でも最後は OSC 52 頼みになり、外側のターミナルが受け付けるかどうかで結果が決まります。Mac 上で直接 Herdr を動かすなら `pbcopy` が使えるので、この問題は起きません。

## Ghostty でコピーできるのは OSC 52 を受け付けるから

Ghostty は OSC 52 の書き込みを既定で許可しています。コンテナの中から Mac のクリップボードを更新するには、外側のターミナルがその書き込み要求を受け付ける必要があります。Terminal.app から Ghostty へ切り替えてコピーできた結果は、この経路の違いで説明できます。 [Ghostty の clipboard-write 設定](https://ghostty.org/docs/config/reference#clipboard-write)

Terminal.app は OSC 52 に対応していないとする報告が複数あります。OSC 52 を `pbcopy` に中継するツール（[osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty)、[CliPTY](https://codeberg.org/torakoya/clipty)）も、Terminal.app が対応していないことを前提に作られています。ただし、Herdr の外で成功したテストの結果は、そのとき使ったターミナルでの結果です。Terminal.app 単体で同じ OSC 52 コマンドを実行した結果は未確認です。

## 似た報告

- **jcode** では、Terminal.app でドラッグ選択するとコピー済みと表示されるものの、クリップボードは変わらないという報告。報告者は、その環境の Terminal.app が OSC 52 を受け付けなかったと説明している。 [jcode #505](https://github.com/1jehuang/jcode/issues/505)
- **Hermes Agent** でも、Terminal.app で `/copy` を実行した後にクリップボードが更新されない事例。 [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664)
- **Herdr** でも、コピー後に前の内容が貼り付く事例。メンテナーによると、OSC 52 は一方向なので、手元のクリップボードが実際に更新されたかを Herdr 側では確認できない。 [Herdr #2399](https://github.com/herdrdev/herdr/issues/2399)
