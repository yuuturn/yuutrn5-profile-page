# yuutrn5-profile-page

**yuuturn5** の静的プロフィールページ。Astro(静的出力)でビルドし、Cloudflare Workers(Workers Builds)にデプロイする。

詳細な作業ルールは [AGENTS.md](./AGENTS.md) を参照。

## コマンド

| コマンド           | 内容                                        |
| :----------------- | :------------------------------------------ |
| `npm run dev`      | 開発サーバーを起動(`localhost:4321`)       |
| `npm run build`    | 本番ビルド(`./dist/` に静的出力)          |
| `npm run preview`  | ビルド結果をローカルでプレビュー            |

## デプロイ

Cloudflare Workers Builds (Git 連携) を使用する。Astro が生成した `./dist` を静的アセットとして配信し、Worker スクリプトは追加しない。

- ビルドコマンド: `npm run build`
- 現行のデプロイコマンド: `npx wrangler versions upload`
- Cloudflare CLI (`cf`) への切り替え後のデプロイコマンド: `npm run upload`

`npm run upload` は `cf workers versions create ./dist` を実行する。Astro の再ビルドはせず、新しいバージョンのアップロードだけを行い、本番トラフィックの割り当ては変更しない。

### Workers Builds を Cloudflare CLI に切り替える

1. ローカルで `npm ci`、`npm run build`、`npm run upload -- --dry-run` を実行する。dry run に Cloudflare の認証は不要で、アップロードも行わない。
2. この移行が `main` に入り、現行コマンドでのビルドが成功したら、Cloudflare ダッシュボードの対象 Worker → **Settings** → **Build** で、デプロイコマンドを `npm run upload` に変更する。ビルドコマンドは変更しない。
3. プレビュービルドに別コマンドを設定している場合は、現在の方式も維持する。Version URL を使う `npx wrangler versions upload` は `npm run upload` に、Worker Previews を使う `npx wrangler preview` は `npx cf previews deploy ./dist` に置き換える。
4. 次のビルドでバージョンがアップロードされ、必要に応じてプレビューも作成されることを確認する。失敗時はダッシュボードのコマンドを元に戻す。確認後、どのビルドも Wrangler を使っていなければ `wrangler.jsonc` と `.gitignore` の `.wrangler/` を削除できる。

CI の認証やアカウント選択でエラーが出た場合は、[cf の CI 認証設定](https://developers.cloudflare.com/cf/ci/#provide-credentials)を確認する。

Node.js は [`.node-version`](./.node-version) の `22.23.5` を使用する。
