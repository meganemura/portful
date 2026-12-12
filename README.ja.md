# portful

[English](README.md)

git worktree を使って複数のブランチで並行して開発する場合でも、フロントエンドの開発サーバーなどのクライアントが接続するポートは 1 つです。
worktree を切り替えるたびに、いま動いているサーバを止めて、別の worktree で立ち上げ直すことになります。
`portful` を使うと、この再起動が不要になります。
worktree ごとにバックエンド(たとえば Rails アプリ)のサーバを別ポートで起動したままにします。
固定ポートで待ち受ける小さなリバースプロキシが、そのうち「アクティブ」な worktree にリクエストを転送します。
切り替えは次のリクエストから反映されます。
クライアントの再起動も `.env` の書き換えも `cd` も要りません。

名前は [portless](https://portless.sh/) への返答です。
portless はポート番号を `.localhost` の名前に置き換えますが、portful ではポートが主役です。
すべてのクライアントが見る固定ポートが 1 本あり、その後ろで worktree ごとにもう 1 本ずつ動きます。
同じことをする部分では portless のコマンドと設定の形をそのまま借りているので、portless を使っている人はもう一冊マニュアルを読まずに使えます。
[portless から来た人へ](https://github.com/meganemura/portful/blob/main/docs/migration/README.ja.md#portless-から来た人へ)を参照してください。

direnv やシェルの alias のようなディレクトリ単位のツールが影響できるのは、これから起動するプロセスだけです。
すでに動いているクライアントの向き先は変えられません。
その「すでに動いているクライアントの向き先を変える」ことが、portful の存在理由です。

- いまいる worktree のサーバを起動: `portful`(= `portful run`)
- worktree を指定してサーバを起動: `portful serve api/feature-x`
- プロキシの向き先 worktree を切り替え: `portful use`
- 各固定ポートの現在の行き先を一覧: `portful list`
- worktree に `cd` せずに単発コマンドを実行: `portful exec`

- [portless からの移行](https://github.com/meganemura/portful/blob/main/docs/migration/README.ja.md)
- [サービスの設定](https://github.com/meganemura/portful/blob/main/docs/configuration/README.ja.md)
- [コマンド一覧](https://github.com/meganemura/portful/blob/main/docs/commands/README.ja.md)
- [シェル補完、ペイン、herdr、タスク](https://github.com/meganemura/portful/blob/main/docs/integrations/README.ja.md)
- [開発手順](https://github.com/meganemura/portful/blob/main/docs/development/README.ja.md)

## これが不要な人

- git worktree をそもそも使っていないなら、出番はありません。
- クライアント側を気軽に再起動できる、あるいは接続先を env 変数や設定ファイルから読み直せる構成なら、そのポートを直接向ければ済みます。
- 同時に動かす worktree が常にひとつだけなら、従来通り `cd` して立ち上げ直すだけで十分です。

## 動作要件

- Node.js 24 以上(開発は Node 26 で実施)
- macOS または Linux(POSIX の `sh` とプロセスグループに依存し、ポート競合の診断に `lsof` を使います)
- `git`(worktree の列挙に `git worktree list` を使用)
- ピッカー([peco](https://github.com/peco/peco) / [fzf](https://github.com/junegunn/fzf))は任意。
  どちらかが `PATH` にあれば worktree の選択に自動で使われ、どちらも無ければ番号入力のプロンプトにフォールバックします

## インストール

```sh
npm install -g portful
```

配布しているのは依存を取り込んだ 1 ファイルなので、install で入るのはこのパッケージだけです。

チェックアウトから開発する場合:

```sh
git clone https://github.com/meganemura/portful.git
cd portful
npm install
./bin/portful.js <command>
```

この入口は [tsx](https://github.com/privatenumber/tsx) 経由で `src/` の TypeScript を直接実行するので、編集は次のコマンドから反映されます。ビルドは挟みません。
`npm link` すると `portful` という名前で `PATH` に入ります。

## クイックスタート

```sh
# 1. リポジトリを登録(マシンごとに一度。どのリポジトリがどこにあるか)
mkdir -p ~/.config/portful
cat > ~/.config/portful/config.json <<'JSON'
{ "repos": { "api": { "path": "~/work/api" } } }
JSON

# 2. リポジトリにポートを与える。このファイルはチェックアウトの中に置くので、
#    コミットすれば同じ設定が全員に渡る。
cat > ~/work/api/portful.json <<'JSON'
{
  "fixedPort": 3000,
  "portRange": [3101, 3199],
  "serve": "bundle exec rails s -p {port}"
}
JSON

# 3. worktree ごとにサーバを立ち上げておく(ターミナルのタブを分けてフォアグラウンドで)
portful serve api/feature-x
portful serve api/feature-y      # 別のタブで

# 4. 固定ポートにプロキシを立てる(さらに別のタブ、これもフォアグラウンド)
portful proxy start api

# 5. 固定ポートの向き先を好きなタイミングで切り替える
portful use api                  # ピッカーが開き、次のリクエストから反映
```

`PORT` 環境変数を読むサーバなら `serve` は要りません。
書かずにおけば、worktree の中で `portful` を打つだけで、そのプロジェクトの `dev` スクリプトが `PORT` 付きで起動します。

同じ流れを図にすると、次のようになります。
2回目のリクエストは、何も再起動せずに feature-y に届きます:

```mermaid
sequenceDiagram
    participant C as クライアント (常に :3000)
    participant P as portful プロキシ (:3000)
    participant X as api/feature-x (:3101)
    participant Y as api/feature-y (:3102)
    Note over X,Y: どちらも portful serve で起動済み
    C->>P: GET /todos
    P->>X: 転送 (アクティブ: feature-x)
    Note over C,Y: $ portful use api/feature-y(アクティブを切り替え)
    C->>P: GET /todos
    P->>Y: 転送 (転送先はリクエストごとに読み直し)
```

この図は通常の HTTP リクエストの場合です。
WebSocket 接続は、開いたときに一度だけルーティングされます(「制約とトラブルシューティング」参照)。

プロキシは使うときだけ起動すれば十分です。
起動していないあいだは `fixedPort` を何も占有せず、他のコマンドはそれまで通りに動きます。

## 制約とトラブルシューティング

まず `portful doctor` を実行してください。
設定・ポート・state を読み取り専用でひと通り確認するだけで、下記のほとんどの原因が分かります。

- **WebSocket は接続時にルーティングされ、切り替え時には動かない。**
  upgrade リクエスト(Rails ActionCable、Vite/webpack の HMR)は、接続が開かれた時点でアクティブな worktree に転送されます。
  確立済みの接続は `use` で切り替えても移動せず、次の新規接続から新しい worktree に反映されます。
  実際には ActionCable や HMR のクライアントは自分で再接続するため、再接続した瞬間に新しい worktree に繋がり、ほとんど気になりません。
  101 のハンドシェイクレスポンスはそのまま中継されるため、通常の HTTP レスポンスと違い `X-Portful-Worktree` ヘッダは付きません。
- **`status` が報告するのはプロセスの生存であって、疎通ではない。**
  想定と違うポートやインターフェースに bind してしまったサーバは、稼働中と表示されたままプロキシは 502 を返します。
  `status` と現実が食い違うときは、`lsof -i :<port>` で実際に listen しているプロセスを確認してください。
- **ポートの空きチェックはすり抜けられることがある。**
  空きの確認は IPv4/IPv6 のワイルドカードアドレスへの bind で行うため、インターフェースを問わず他プロセスを検知できます。
  それでも、チェックの直後、新しいサーバが bind するまでのわずかな時間差は残ります。
  この間に sticky ポートを他プロセスに奪われると、新しいサーバは `EADDRINUSE` で即死することがあります。
  `portful serve` の直後に数秒以内でサーバが落ちる場合、表示されるヒントが「割り当てポートが(`lsof` によれば)他プロセスに握られている」のか「定番の `.env` / `node_modules` の未コピーらしい」のかを教えてくれます。
- **`stop` は最大2秒待ってから諦める。**
  `SIGTERM` を送った後、実際にプロセスが終了するまでポーリングします。
  2秒経っても生きていれば(`SIGTERM` をトラップしている、あるいは単に終了処理が遅い)、あえて `portful status` の一覧に残したままにします。
  `stop` は成功したふりをせず、警告付きで exit 1 になります。
- **worktree 間で開発用データベースを共有しがち。**
  マイグレーションが分岐したブランチ同士を同じデータベースに向けて動かすと、どちらかが壊れ得ます。
  頻繁に切り替えるなら worktree ごとのデータベース名を検討してください。
- **転送先の TLS 証明書は検証しない。**
  `https.backend` を `true` にすると、worktree のサーバへのリクエストは https で送られますが、証明書の検証はあえて省いています。
  mkcert のローカル CA は Node の信頼ストアに入っておらず、この通信は loopback に閉じた開発用途なので、検証の手間に見合わないためです。
- **`serve` テンプレートの `{<repo>.port}` を使う URL のスキーム(`http://` か `https://`)は設定側の責任。**
  portful が置換するのはポート番号だけです。
  `API_URL=http://127.0.0.1:{api.port}` を `https://` にすべきかどうかは `api` 自身の `https` の設定次第で、portful 側で検証することはできません。

## ライセンス

MIT です。
[LICENSE](LICENSE) を参照してください。
