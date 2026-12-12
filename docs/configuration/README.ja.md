# サービスの設定

[portful](../../README.ja.md)

## 設定

設定は portless と同じく 2 階層に分かれます。

**ユーザ階層のファイル**は `$XDG_CONFIG_HOME/portful/config.json`(未設定なら `~/.config/portful/config.json`)です。
どのリポジトリがあってチェックアウトがどこにあるかを登録します。これはリポジトリの中のファイルには書けない情報です:

```json
{
  "repos": {
    "api":   { "path": "~/work/api" },
    "front": { "path": "~/work/front" }
  },
  "picker": { "command": "fzf --height 40% --reverse" }
}
```

**リポジトリ階層のファイル**は、リポジトリ本体のチェックアウトに置く `portful.json`、または `package.json` の `"portful"` キーです。
プロジェクトに属する設定を持ちます:

```json
{
  "fixedPort": 3000,
  "portRange": [3101, 3199],
  "serve": "bundle exec rails s -p {port}"
}
```

優先順位はひとつの規則です。ユーザ階層のエントリがリポジトリ階層の両方に勝ち、`package.json` のキーが `portful.json` に勝ちます(portless と同じ)。
ポートはマシンごとに割り当てるものなので、手元のマシンがリポジトリの提案に勝ちます。

### キー

- `path`(ユーザ階層のみ)はリポジトリ本体のチェックアウトを指し、`~` 展開に対応します。
  portful は worktree を作りません。`git worktree add` で自分で追加してください。`git worktree list` に出るもの(本体のチェックアウトを含む)がすべて選択対象になります。
- `fixedPort` は他のサービスが常に叩くポートです。
- `portRange` は `[min, max]` で、各 worktree に割り当てるポートの範囲です。
- `serve` は省略できます。書いた場合は `sh -c` で実行され、`{port}` がその worktree に割り当てられたポートに置換されます。
  env 変数のプレフィックスも書けます(`"serve": "PORT={port} bin/dev"`)。
  書いた `serve` にはリテラルの `{port}` が必要です。無いと、サーバはフレームワークの既定ポートを bind する一方で、`status` とプロキシは割り当てたポートにいると信じ続けます。
- `script` は `serve` が無いときに実行する `package.json` のスクリプト名で、既定は `dev` です。
  パッケージマネージャは worktree のロックファイルから決めます。`pnpm-lock.yaml`、`yarn.lock`、`bun.lockb`、`package-lock.json` の順に見て、無ければ npm です。
- `serve` は `{<repo>.port}` で他の登録済みリポジトリのポートを参照できます。
  `front` のテンプレートを `"API_URL=http://127.0.0.1:{api.port} PORT={port} npm run dev"` にすると、`{api.port}` は `api` のアクティブな worktree が使っているポートに解決されます(まだ無ければ割り当てます)。
  複数リポジトリの worktree を結線したままにできるのはこの仕組みです。下の「タスク」に全体の流れがあります。
- `portful.json` に `name` を書く場合は、そのリポジトリを登録した名前と一致させてください。食い違うと、両方の名前を出して設定の読み込みに失敗します。

portful が起動するサーバには `PORT`、`HOST`、`PORTFUL_URL` が渡ります。
`PORTFUL_URL` はクライアントが使う固定ポートのアドレスで、その worktree 自身のポートではありません。

一度 `portful serve` したことのある worktree は、再起動をまたいで同じポートを使い続けます(sticky な割り当て)。
割り当て時にそのポートが埋まっていた場合だけ、`portRange` の次の空きポートを使います。
この占有チェックには限界があります(「制約」参照)。

設定を読み込む時点でリポジトリをまたいだポートの衝突を検査します。
2 つのリポジトリが同じ `fixedPort` を使うことはできず、`portRange` どうしも重なれません。
どのリポジトリの `fixedPort` も、どのリポジトリの `portRange`(自分自身のものを含む)にも入ってはいけません。
いずれも該当するリポジトリ名を挙げて、その場で読み込みに失敗します。

### https

すでに mkcert などの証明書で動いている worktree サーバのために、リポジトリは `https` オブジェクトを持てます:

```json
{
  "fixedPort": 3000,
  "portRange": [3101, 3199],
  "https": {
    "cert": "~/certs/localhost.pem",
    "key": "~/certs/localhost-key.pem",
    "backend": true
  }
}
```

- `cert`/`key` は固定ポートの listener 自体を TLS 終端します。
  mkcert が `localhost`/`127.0.0.1` 向けに発行したペアは、worktree のサーバがすでに信頼しているものと同じなので、そのまま指せることがほとんどです。
  両方を設定するか、両方省くかのどちらかです。どちらかのパスが存在しない、または読めない場合は、その場で設定の読み込みに失敗します。両方とも `path` と同じく `~` 展開に対応します。
- `backend`(既定 `false`)は、プロキシから worktree のサーバへの接続を http ではなく https にします。バックエンド自身が TLS 終端する構成向けです。
  `cert`/`key` とは独立です。平文 http の listener から https のバックエンドへも、TLS 終端する listener から平文 http のバックエンドへも、どの組み合わせでも動きます。
- `https` オブジェクトが無ければ、プロキシは平文 http で受けて平文 http で送ります。

portful は認証局を作りませんし、システムの信頼ストアにも触りません。すでに持っているペアを指してください。

### ピッカー

`use` と `task add` が worktree の選択に開くピッカーは、上のユーザ階層の `picker` オブジェクトで指定します。
候補行を stdin から読み、選ばれた行を stdout に出すコマンドなら何でも使えます。
未設定なら peco、次に fzf を自動検出し、どちらも無ければ番号入力のプロンプトになります。

設定ファイルが無い場合、`portful` はサンプルを表示して終了します。
