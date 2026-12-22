# Akyobox

最終更新日: 2026-03-11

## 概要

Akyobox は、Akyoゲームをまとめた Web ポータルです。  
**トップページ (`/`) はポータルページとして機能し、公開中ゲームへの導線を提供するのが主目的です。**

現在の公開中タイトル:

- `激烈!! デビルヤギAkyo叩き` (`/games/whack-a-devilyagiakyo/`)

公開URL:

- `https://akyobox.vercel.app`

## トップページの役割（重要）

トップページ (`app/page.tsx`) は、次の責務を持つ「Akyoゲームのポータル画面」です。

- ポータルロゴ表示（`public/logo_akyobox.png`）
- 公開中ゲームカードの表示
- 各ゲームURLへの遷移導線（`/games/...`）

ゲーム本体を直接実装するページではなく、**ゲームへの入口を集約するハブ**として運用します。

## 技術スタック

- Next.js 16 (App Router)
- React 19
- TypeScript
- Vercel
- Vercel KV（ランキング保存）
- Unity 6（WebGLビルド）

## ディレクトリ構成

```text
app/
  api/highscores/route.ts     # ランキング API (GET/POST)
  layout.tsx                  # サイト共通メタデータ
  page.tsx                    # トップページ（ポータル）
  page.module.css             # ポータルスタイル

public/
  bg.webp                     # 共通背景
  logo_akyobox.png            # トップページロゴ
  games/
    whack-a-devilyagiakyo/
      index.html              # Unity WebGL ランチャー
      Build/                  # Unityビルド成果物(.br含む)
      TemplateData/           # WebGLテンプレート用CSS/画像

Unity/
  whack-a-devilyagiakyo/      # Unityプロジェクト
```

## ランキング API

エンドポイント: `/api/highscores`

- `GET`: トップランキング取得（キャッシュ無効）
- `POST`: スコア送信（自己ベスト更新 + 名前更新）

実装ファイル:

- `app/api/highscores/route.ts`

データ管理の概要:

- Sorted Set: `highscores`
- 詳細キー: `detail:user:<anonId>`
- `anonId` 必須（匿名ユーザー同士の衝突回避）

## Unity WebGL 運用メモ

`/games/whack-a-devilyagiakyo/` は `public` 配下の静的 Unity WebGL を配信します。  
背景の見え方はポータルと揃えるため、`index.html` と `TemplateData/style.css` の両方で背景指定を持たせています。

### モバイル横向き時のUI挙動

ゲーム操作を優先するため、モバイル横向き（タッチデバイス）では以下を非表示にします。

- 名前入力欄（`#name-box`）
- ランキングパネル（`#ranking`）
- X 共有ボタン（`#share-button`）

対象実装:

- `public/games/whack-a-devilyagiakyo/index.html` 内 CSS の media query

### テンプレート同期（重要）

`Unity/whack-a-devilyagiakyo/Assets/WebGLTemplates/YourTemplate/index.html` を正として運用します。  
Unity再ビルド時に `public/games/whack-a-devilyagiakyo/index.html` が上書きされるため、直接 `public` 側だけを編集しないでください。

- 変更時は `Unity/.../YourTemplate/index.html` と `public/.../index.html` の両方を同時更新する
- PR前に2ファイル差分を確認する（乖離がないことを確認）
- `npm install` 時の `prepare` スクリプトで `.githooks/pre-commit` が有効化され、`public/.../index.html` だけをコミットしようとした場合に同期漏れリマインダーでコミットを停止する
- 意図的にスキップする場合のみ `SKIP_TEMPLATE_CHECK=1 git commit ...` を使う

## ローカル開発

```bash
npm install
npm run dev
```

起動後:

- ポータル: `http://localhost:3000/`
- ゲーム: `http://localhost:3000/games/whack-a-devilyagiakyo/`

## デプロイ

- ホスティング先: Vercel
- 通常運用: `devlop` で作業し、必要に応じて `main` へ反映
- Brotli配信設定: `vercel.json`（Unity Build の `.br` 配信ヘッダー/rewrites）

## PR競合チェック（GitHub Actions）

`main` 向けPRと `main` 更新時に、`.github/workflows/conflict-check.yml` がマージ競合を自動検知します。

- PR更新時: 対象PRブランチに `main` をマージ可能か検証
- `main` 更新時: 既存のオープンPRを再検査
- 競合あり: PRコメントで通知（`<!-- merge-conflict-bot -->` マーカー付き）
- 解消後: 既存の競合通知コメントを自動削除
