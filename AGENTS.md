# portfolio

## プロジェクト概要

自分のポートフォリオサイト。開発経験のケーススタディを掲載していく。

## 技術スタック

- Next.js (App Router) / TypeScript / Tailwind CSS
- デプロイ: Vercel

## ディレクトリ構成

- `src/app/` — ページとレイアウト
- `src/components/` — 再利用可能なUIコンポーネント
- `src/content/` — ケーススタディのコンテンツ
- `docs/adr/` — 技術選定の記録

## コーディング規約

- コンポーネントは関数コンポーネント + 名前付きエクスポート
- 型は明示的に書く。`any` は使わない
- Tailwind のユーティリティクラスを使う。CSS Modules は使わない
- ファイル名: コンポーネントは PascalCase、それ以外は kebab-case

## Git 運用

- Conventional Commits（feat / fix / docs / refactor / test / chore / ci）
- コミットメッセージは日本語
- main への直接 push は禁止。必ず PR 経由
- ブランチ名: `feat/xxx` `fix/xxx` 形式

## 作業時のお願い

- 実装の前に、まず方針を説明してください
- 選択肢が複数ある場合は、トレードオフを添えて提示してください
- 私が理解できない実装は避け、複雑になる場合は理由を説明してください

## 参考

Next.js 固有の書き方については `AGENTS.md` も参照してください。
