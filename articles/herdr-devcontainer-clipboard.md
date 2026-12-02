---
title: "Dev Container を使うと Herdr や Codex でコピーができない"
emoji: "📋"
type: "tech"
topics: ["devcontainer", "macos", "ghostty", "terminal"]
published: false
---

## TL;DR

- Terminal.app から `devcontainer exec` で Dev Container に入り、Herdr や Codex でコピーすると Mac のクリップボードが更新されなかった。Mac 上で直接動かしたときはコピーできた。
- Ghostty では Mac 上の直接実行でも Dev Container の中でも、Herdr と Codex の両方でコピーできた。
- 原因は、コンテナ内の Herdr が **OSC 52**（クリップボード更新を頼む制御シーケンス）を使い、Terminal.app がそれを無視するためだった。Codex のコピー経路は未調査。

## 手元で起きたこと

[Herdr](https://github.com/herdrdev/herdr) は、コーディングエージェントをペインに分けて動かせるターミナルツールです。

Dev Container の中で Herdr を使っていたところ、ペインの文字をドラッグで選択できるのに、Mac 側のエディタへ貼り付けると直前にコピーしていた別の文字列が出てきました。Terminal.app から入った同じ Dev Container 内の Codex でも同様で、ドラッグ選択だけでも `Cmd+C` を押してもクリップボードが更新されませんでした。

一方、ターミナルを Ghostty に切り替えてから Dev Container に入ると、Herdr でも Codex でも問題なくコピーできました。

手元の検証環境は次のとおりです。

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

### Dev Container を通したときだけ起きる

Dev Container が関係しているかを確かめるため、コンテナに入らず Mac 上で直接 Herdr と Codex を動かしてみました。Terminal.app でも Ghostty でも、どちらも普通にコピーできました。

同じ Terminal.app から `devcontainer exec --workspace-folder . bash` でコンテナに入った途端、どちらもコピーできなくなります。手元では Dev Container を通したときだけ起きる現象でした。

| 動かす場所 | Terminal.app | Ghostty |
| --- | --- | --- |
| Mac 上で直接 | コピーできた | コピーできた |
| Dev Container の中 | コピーできない | コピーできた |

## 原因の切り分け

なぜ Terminal.app と Dev Container の組み合わせだけコピーできないのか、Herdr 側とターミナル側のどちらに問題があるかを切り分けました。

### Herdr のコピー操作はどれも効かない

まず、Terminal.app から入ったコンテナ内で、Herdr が用意しているコピー方法を一通り試しました。

| 試した操作 | 結果 |
| --- | --- |
| ペイン内の文字をドラッグしてマウスを離す | 選択はできるが、貼り付けると前の値が出る |
| コピーモードで範囲を選び、`y` でコピーする | 貼り付けると前の値が出る |
| `Shift` を押しながらドラッグする | `Copied` のような完了表示は出るが、貼り付けると前の値が出る |
| ペイン内で OSC 52 を送るコマンドを実行する | 貼り付けると前の値（そのコマンドを貼るために直前にコピーしていた全文）が出る |

見た目上はコピーできたように振る舞う操作も含め、どの方法でも Mac のクリップボードは更新されませんでした。

### OSC 52 だけを比べると、Terminal.app が止めていた

4 つ目の操作に出てきた **OSC 52** は、ターミナル内のプログラムが外側のターミナルにクリップボードの更新を頼むための[制御シーケンス](https://ghostty.org/docs/vt/osc/52)です。

Herdr の不具合かターミナル側の挙動かを切り分けるため、Herdr を使わずに OSC 52 を直接標準出力へ流して、Terminal.app と Ghostty を比べました。

```sh
printf '\033]52;c;%s\007' "$(printf %s herdr-test | base64)"
```

手順は次のとおりです。

1. Mac 側のクリップボードを `before` にしておく
2. 上のコマンドをコンテナ内（`devcontainer exec`）と Mac 上の直接実行で試す（直接実行では `host-test` に変える）
3. Mac 側で `pbpaste` を実行し、クリップボードの中身を確認する

| OSC 52 を送った場所 | Terminal.app | Ghostty |
| --- | --- | --- |
| Dev Container の中 | `before` のまま | `herdr-test` に変わった |
| Mac 上で直接 | `before` のまま | `host-test` に変わった |

Terminal.app は、コンテナを通さない Mac 上の直接実行でも OSC 52 を無視しました。つまり、OSC 52 を止めていたのは `devcontainer exec` ではなく **Terminal.app 自身** でした。Ghostty はどちらの経路でも受け付けています。

## なぜ Dev Container のときだけ起きるのか

ここまでの結果から、「Mac 上で直接動かしたときは Terminal.app でもコピーできたのに、なぜコンテナに入るとダメになるのか」が見えてきます。仕組みを調べるため、Herdr 0.9.5 のソースコードと周辺ツールの情報を確認しました。

```mermaid
flowchart LR
  subgraph Direct["Mac 上で直接 (Terminal.app / Ghostty)"]
    H1["Herdr 0.9.5"] -->|"pbcopy"| CB1["Mac クリップボード (成功)"]
  end
  subgraph Container["Dev Container 内 (devcontainer exec)"]
    H2["Herdr 0.9.5"] -->|"Linux 用コピー失敗 → OSC 52"| T1["Terminal.app (無視)"]
    H3["Herdr 0.9.5"] -->|"Linux 用コピー失敗 → OSC 52"| T2["Ghostty (許可)"] --> CB2["Mac クリップボード (成功)"]
  end
```

### Herdr はコンテナ内で OSC 52 にフォールバックする

[Herdr 0.9.5 のコピー処理](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L337-L379)を読むと、クリップボードへの書き込みは次の二段構えになっていました。

1. まず OS のコピー機能で書き込む（[macOS 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/macos.rs)は `pbcopy`、[Linux 版](https://github.com/herdrdev/herdr/blob/v0.9.5/src/platform/linux.rs)は `WAYLAND_DISPLAY` があれば `wl-copy`、`DISPLAY` があれば `xclip` か `xsel`）
2. 失敗したときだけ、OSC 52 で外側のターミナルにコピーを頼む

ただし、リモート環境とみなす条件に当たるときは 1 を飛ばし、最初から OSC 52 を使います。判定条件は `SSH_CONNECTION`・`SSH_TTY`・`VSCODE_IPC_HOOK_CLI` のいずれか、または WSL 環境です。

手元の Dev Container 内で環境変数を確認したところ、`DISPLAY` と `WAYLAND_DISPLAY` はありませんでした。OSC 52 優先の判定に使う 3 つの変数も未設定でした。コードどおりであれば、Linux 用のコピー機能が失敗して OSC 52 にフォールバックするため、**コピーできるかどうかは外側のターミナルが OSC 52 を受け付けるかで決まります**。

念のため、Terminal.app から入ったコンテナ内で `VSCODE_IPC_HOOK_CLI` を設定した別セッションも作りました。最初から OSC 52 を使う経路に固定してドラッグコピーを試しましたが、やはりコピーできませんでした。

:::message
VS Code の統合ターミナルから Dev Container を開くケースは試していません。統合ターミナルでは `VSCODE_IPC_HOOK_CLI` が設定されるため、最初から OSC 52 経路になる見込みです。コピーできるかは統合ターミナルの OSC 52 対応次第と考えられます（コードからの推定）。
:::

### Terminal.app は OSC 52 を無視する

Terminal.app が OSC 52 に対応していないことは、ほかのツールでも前提になっていました。OSC 52 を `pbcopy` に中継するツール（[osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty)、[CliPTY](https://codeberg.org/torakoya/clipty)）は、まさにこの非対応を補うためのものです。

同じ症状の報告も、Terminal.app 環境で見つかりました。

- [jcode #505](https://github.com/1jehuang/jcode/issues/505): ドラッグ選択でコピー済みと表示されてもクリップボードが変わらない報告（Terminal.app が OSC 52 を受け付けないためと説明されている）
- [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664): Terminal.app で `/copy` を実行してもクリップボードが更新されない事例

対照的に、Ghostty は [`clipboard-write` 設定](https://ghostty.org/docs/config/reference#clipboard-write)の既定で OSC 52 による書き込みを許可しており、手元の比較結果とも一致します。

### 原因は Dev Container ではなく「2 つの条件の重なり」

まとめると、この問題は Dev Container 特有のバグではなく、次の 2 つが同時に重なったときに起きます。

1. Mac のクリップボードに直接書けない環境（手元では Dev Container）で動かしている
2. 外側のターミナルが OSC 52 を無視する（手元では Terminal.app）

Mac 上で直接動かしたときに問題が起きないのは、Herdr が `pbcopy` で直接クリップボードに書けるため、ターミナルの OSC 52 対応に依存しないからです。

SSH 先で動かす場合も 1 つ目の条件に当てはまるため、同様に起きる見込みです（手元では未検証）。[Herdr #2399](https://github.com/herdrdev/herdr/issues/2399) でもメンテナーが、SSH や WSL ではネイティブのクリップボードがリモート側になるため、ホストへのコピーには外側のターミナルの OSC 52 対応が要ると説明しています。

Codex についても、手元では Terminal.app でコンテナに入ったときだけコピーできなくなり、Ghostty から入ったコンテナではコピーできました。Herdr と同じ条件で再現・解消していますが、Codex 側のコピー実装は調べていないため、内部の経路まで同じかは未確認です。

:::message
なお [Herdr #2399](https://github.com/herdrdev/herdr/issues/2399) には、ローカルの macOS 上で Herdr 0.8.0 と Warp を組み合わせた際にコピーが効かなかった報告もあります。そのケースでは Warp への OSC 52 直送りは成功しているため、本記事の 2 条件とは別原因の事象です。
:::

## 回避策

手元の環境では、原因の 2 条件のうちターミナル側を変えることで解決できました。

### OSC 52 に対応したターミナルを使う（手元で確認済み）

Ghostty に切り替えると、Dev Container 内の Herdr と Codex の両方でコピーできるようになりました。Herdr については、ソースの仕組み上ほかの OSC 52 対応ターミナルでも同様に動く見込みです（Ghostty 以外は未検証）。

### Terminal.app のまま中継ツールを挟む（未検証）

Terminal.app を使い続けたい場合、OSC 52 を `pbcopy` へ中継する [osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty) や [CliPTY](https://codeberg.org/torakoya/clipty) を挟む選択肢もあります（手元では未検証）。

## 参考リンク

- [herdrdev/herdr - src/selection.rs (v0.9.5)](https://github.com/herdrdev/herdr/blob/v0.9.5/src/selection.rs#L337-L379)
- [herdrdev/herdr #2399](https://github.com/herdrdev/herdr/issues/2399)
- [Ghostty Docs - OSC 52](https://ghostty.org/docs/vt/osc/52)
- [Ghostty Docs - clipboard-write](https://ghostty.org/docs/config/reference#clipboard-write)
- [jcode #505](https://github.com/1jehuang/jcode/issues/505)
- [Hermes Agent #15664](https://github.com/NousResearch/hermes-agent/issues/15664)
- [osc52pty](https://pkg.go.dev/github.com/roy2220/osc52pty) / [CliPTY](https://codeberg.org/torakoya/clipty)
