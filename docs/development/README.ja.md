# 開発手順

[portful](../../README.ja.md)

## 開発

```sh
npm install
npm test        # node:test。テストが実際の設定や state に触れることはありません
npm run archstrict        # archstrict.config.ts のモジュール境界と層の順序
npm run build && npm run test:scenarios   # features/ の nukadoko シナリオを dist/cli.js に対して実行
```

`npm run test:scenarios` は、このツールの目的である切り替えを [nukadoko](https://github.com/meganemura/nukadoko) のシナリオとして走らせます。
2 つの worktree をそれぞれのポートで serve し、固定ポートにプロキシを置き、`portful use` で次のリクエストの行き先を移します。
ビルドした `dist/cli.js` を、使い捨ての config と state のディレクトリで動かします。
CI は Node 24 と 26 で、型チェック、テスト、`archstrict`、ビルド、シナリオを走らせます。

チェックアウトから動かす場合、CLI は tsx 経由で `src/` の TypeScript を直接実行するので、編集にビルドは要りません。
`npm run build` は publish のためだけにあります。tsup が `src/cli.ts` と依存をまとめて 1 つの `dist/cli.js` にし、npm パッケージが配るのはそれだけです。
`npm run type-check` は `tsc --noEmit`、`prepublishOnly` は type-check・テスト・ビルドをこの順で走らせます。
`src/commands/*.ts` が各サブコマンドのハンドラで、`src/proxy.ts` がリバースプロキシの実装本体です(`src/commands/proxy.ts` はその薄い CLI ラッパー)。
`src/portRefs.ts` が `{<repo>.port}` の解決、`src/tasks.ts` が結線ズレ検知とタスクの一致判定ロジック、`src/picker.ts` が `use` と `task add` で共有するピッカー(`picker` の設定、無ければ peco/fzf の自動検出、それも無ければ番号選択)です。
`src/overview.ts` が `status`/`status --json` 双方の元データを集約します。
`src/mux.ts` が `portful ui` の `serve`/`proxy` 起動に使うマルチプレクサアダプタの実装、`src/ui/` が `portful ui` の行モデル、キー処理、描画のロジックです(`src/commands/ui.ts` はその薄いターミナル/イベントループラッパー)。
`src/prune.ts` はもう存在しない worktree が残した state エントリの検出ロジックで、`portful prune`、`portful doctor` の state セクション、`status`/`ui` の `(worktree gone)` 印で共有しています。
実行時の state は `$XDG_STATE_HOME/portful/state.json`(デフォルトは `~/.local/state/portful/state.json`)に置かれます。

`src/dispatch.ts` は予約コマンド名と、最初の語がリポジトリ名かコマンドかを判定する規則を持ちます。
`src/cli.ts` は import した時点で CLI 本体が走るので、そこから切り出してあります。
`src/startCommand.ts` は `serve` テンプレートが無い worktree について、`package.json` のスクリプトとパッケージマネージャを見つけます。
`src/config.ts` はユーザ階層の `config.json` と、各リポジトリの `portful.json` および `package.json` のキーをマージします。
`docs/portless-alignment.md` に、portless の表面のどこを採り、なぜ `alias` を採らなかったかを記録しています。
