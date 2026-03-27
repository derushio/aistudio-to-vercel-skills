# aistudio-to-vercel-skills

Google AI Studio からエクスポートされたアプレットを Vercel にデプロイするための Claude Code スキル集。

## スキル一覧

| スキル | 説明 |
|--------|------|
| `ai-studio-export` | AI Studio エクスポート構成の理解と Vercel 移行チェックリスト |
| `firebase-auth-domain` | Firebase Auth 承認済みドメインの管理（`auth/unauthorized-domain` エラー対処） |
| `gcp-project-identification` | GCP プロジェクトの特定と安全な操作（取り違え防止） |
| `vercel-deploy` | Vercel へのプレビュー・本番デプロイ手順 |
| `vercel-env` | Vercel 環境変数の追加・確認・削除 |
| `vercel-link` | Vercel プロジェクトへの安全なリンク手順 |
| `vercel-nextjs-config` | Next.js × Vercel デプロイ設定の注意点（`standalone` 除去等） |

## インストール方法

```bash
npx skills add https://github.com/<your-username>/aistudio-to-vercel-skills
```

または、リポジトリをクローンしてローカルからインストール:

```bash
git clone https://github.com/<your-username>/aistudio-to-vercel-skills
npx skills add ./aistudio-to-vercel-skills
```

## 使い方

インストール後、Claude Code に以下のような質問をすると自動的に対応するスキルが発動します:

- 「AI Studio からエクスポートしたアプリを Vercel にデプロイしたい」→ `ai-studio-export`
- 「`auth/unauthorized-domain` エラーが出る」→ `firebase-auth-domain`
- 「GCP プロジェクト ID を確認したい」→ `gcp-project-identification`
- 「Vercel にデプロイする」→ `vercel-deploy`
- 「環境変数を設定したい」→ `vercel-env`
- 「`vercel link` を実行したい」→ `vercel-link`
- 「`next.config.ts` の設定を確認したい」→ `vercel-nextjs-config`

## 対象ユースケース

- Google AI Studio からエクスポートした Next.js アプレットの Vercel 移行
- Firebase Auth + Firestore を使うアプリの Vercel デプロイ
- Gemini API を使うアプリの環境変数管理

## ライセンス

MIT
