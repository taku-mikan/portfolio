# portfolio

開発経験を積みながら、その過程と成果を記録していくためのポートフォリオサイト。

🔗 **公開URL**: https://portfolio-five-omega-53.vercel.app/

---

## なぜ作ったか

エンジニアとしての実力を示す材料として、**「何を作ったか」だけでなく「どう作ったか」が残る場所**が欲しかった。

技術スタックの一覧は誰でも書ける。それより、なぜその技術を選んだのか、どこで詰まって何を学んだのかを残すほうが、自分にとっても読む人にとっても価値がある。このリポジトリはその方針で運用している。

サイト本体はまだ最小構成。これから約10ヶ月かけて、開発したプロジェクトのケーススタディを順次追加していく。

---

## 技術スタック

| 領域           | 採用技術                | 選定理由                                                                                    |
| -------------- | ----------------------- | ------------------------------------------------------------------------------------------- |
| フレームワーク | Next.js 16 (App Router) | 静的生成でホスティングコストを抑えつつ、将来ケーススタディを動的に扱う余地を残すため        |
| 言語           | TypeScript              | 型でミスを早期に検出する。CI で `tsc` を回して担保                                          |
| スタイリング   | Tailwind CSS v4         | クラス名の設計に悩む時間を削る。1人開発では命名規約の統一コストが実質ゼロになる利点が大きい |
| ホスティング   | Vercel                  | Next.js との統合が最も薄い設定で済む。PR ごとのプレビュー環境が標準で付く                   |
| CI             | GitHub Actions          | Lint / 型チェック / ビルドを PR ごとに自動実行                                              |

---

## セットアップ

```bash
git clone https://github.com/taku-mikan/portfolio.git
cd portfolio
npm install
npm run dev
```

http://localhost:3000 を開く。

### 利用可能なコマンド

| コマンド            | 内容                                       |
| ------------------- | ------------------------------------------ |
| `npm run dev`       | 開発サーバーを起動                         |
| `npm run build`     | 本番ビルド                                 |
| `npm run start`     | ビルド済みアプリを起動                     |
| `npm run lint`      | ESLint による静的解析                      |
| `npm run typecheck` | Next.js の型生成 + TypeScript の型チェック |

> `typecheck` が `next typegen && tsc --noEmit` になっているのは、`LayoutProps` などの型が Next.js によって自動生成されるため。生成前に `tsc` を実行すると CI で「型が見つからない」エラーになる（[該当の修正](https://github.com/taku-mikan/portfolio/commit/2368d17)）。

---

## ディレクトリ構成

```
app/                  # ページとレイアウト（App Router）
  layout.tsx          # ルートレイアウト
  page.tsx            # トップページ
  globals.css         # グローバルスタイル
public/               # 静的ファイル
docs/adr/             # 技術選定の記録（Architecture Decision Record）
.github/workflows/    # CI 定義
AGENTS.md             # AI コーディングエージェント向けのプロジェクト規約
```

---

## 開発の進め方

1人開発だが、チーム開発を想定した運用ルールを敷いている。手を抜ける場面であえて手を抜かないことで、実務相当のプロセスを身体に入れることが目的。

```
Issue 起票
  └─ ブランチ作成（feat/xxx, fix/xxx）
      └─ 実装 → コミット（Conventional Commits）
          └─ Pull Request
              └─ セルフレビュー（判断の記録をコメントで残す）
                  └─ CI 通過を確認
                      └─ Squash merge → Vercel へ自動デプロイ
```

### ルール

- **`main` への直接 push は禁止**（GitHub Rulesets でブロック）
- **CI が通らないとマージ不可**（Lint / 型チェック / ビルド）
- コミットメッセージは [Conventional Commits](https://www.conventionalcommits.org/ja/v1.0.0/) 形式（`feat:` `fix:` `docs:` `refactor:` `test:` `chore:` `ci:`）
- PR にはセルフレビューのコメントを残す。「なぜこう書いたか」「後で直したい箇所」を記録する

### CI の内容

`.github/workflows/ci.yaml` で、`main` への push と全 PR に対して以下を実行している。

| ステップ   | 内容                                       |
| ---------- | ------------------------------------------ |
| Lint       | ESLint によるコード規約チェック            |
| Type check | 型生成後に `tsc --noEmit` で型エラーを検出 |
| Build      | 本番ビルドが通ることを確認                 |

---

## 今後の方針

以下の順で開発経験を積み、その成果をこのサイトに掲載していく。

1. **バックエンド設計・API** — FastAPI / PostgreSQL による設計・テスト・認証
2. **クラウド / インフラ** — Azure、Terraform による IaC、本番運用と監視
3. **RAG チャットボット** — Azure OpenAI + Google Drive 連携。検索精度の定量評価まで
4. **Go** — 高スループットが必要な処理での採用と、Python 版とのベンチマーク比較

各プロジェクトは「課題 → 制約 → 技術選定の判断 → 結果 → 学び」の形式でケーススタディ化する予定。

---

## ライセンス

MIT
