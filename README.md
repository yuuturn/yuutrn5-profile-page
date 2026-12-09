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

- Build command: `npm run build`
- Deploy command (`main`): `npm run upload`
- Version command (プレビューブランチ): `npm run upload`

`npm run upload` は `cf workers versions create ./dist` を実行する。Astro の再ビルドはせず、新しいバージョンのアップロードだけを行い、本番トラフィックの割り当ては変更しない。

### アップロードのローカル検証

`npm ci`、`npm run build`、`npm run upload -- --dry-run` の順に実行する。dry run に Cloudflare の認証は不要で、アップロードも行わない。

CI の認証やアカウント選択でエラーが出た場合は、[cf の CI 認証設定](https://developers.cloudflare.com/cf/ci/#provide-credentials)を確認する。

Node.js は [`.node-version`](./.node-version) の `22.23.5` を使用する。
