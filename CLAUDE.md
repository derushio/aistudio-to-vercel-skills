# aistudio-to-vercel-skills

Claude Code スキルパッケージリポジトリ。`npx skills add` でインストール可能。

## リポジトリ構造

```
.
├── .claude-plugin/
│   ├── marketplace.json   # マーケットプレイス定義（スキル一覧・メタデータ）
│   └── plugin.json        # プラグイン定義（バージョン・ライセンス等）
├── skills/
│   ├── ai-studio-export/SKILL.md        # AI Studio エクスポート移行ガイド
│   ├── firebase-auth-domain/SKILL.md    # Firebase Auth 承認済みドメイン管理
│   ├── gcp-project-identification/SKILL.md  # GCP プロジェクト特定
│   ├── vercel-deploy/SKILL.md           # Vercel デプロイ手順
│   ├── vercel-env/SKILL.md              # Vercel 環境変数管理
│   ├── vercel-link/SKILL.md             # Vercel プロジェクトリンク
│   └── vercel-nextjs-config/SKILL.md    # Next.js × Vercel 設定
├── CLAUDE.md   # このファイル
└── README.md   # インストール方法・スキル一覧
```

## SKILL.md フォーマット

各スキルは以下の frontmatter を持つ:

```markdown
---
name: <skill-name>
description: "<トリガーキーワードを含む説明文>"
---

（スキル本文）
```

## スキルの追加方法

1. `skills/<new-skill-name>/SKILL.md` を作成
2. `.claude-plugin/marketplace.json` の `skills` 配列に `"./skills/<new-skill-name>"` を追加
