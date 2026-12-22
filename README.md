# Akyobox

最終更新日: 2026-12-22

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
  whack-a-devilyagiakyo/      # 外部 Unity プロジェクトへのローカル参照（下記参照）
```

## Codex での開発

このリポジトリの作業指示は `AGENTS.md` にまとめています。Unity 本体を変更するときは、実体側の `AGENTS.md` も参照してください。

Web 側の画面・API・配信設定はこのリポジトリで管理します。Unity の C#・シーン・アセットは外部の Unity プロジェクトにあります。Web リポジトリの clone や worktree だけでは Unity 本体は揃いません。

### この PC の Unity 配置

- Web リポジトリ: `E:/akyobox`
- Unity の実体: `E:/Unity/whack-a-devilyagiakyo`
- Editor バージョンの正: 実体の `ProjectSettings/ProjectVersion.txt`（確認時は `6000.2.13f1`）
- 既存の Editor 連携: `Packages/manifest.json` に MCP for Unity。Pipeline / UniCli の導入は前提にしません。

`E:/akyobox/Unity` は `E:/Unity` へのジャンクションです。リンク経由のファイルが見つからない場合は実体のパスを使い、ソースが削除されたと即断しないでください。別の PC では実際の配置を確認してください。

`Unity/` は ignore 対象ですが、テンプレートなど過去に追跡されたファイルが残ることがあります。Git の差分と実体のファイルを別々に確認してください。

## ランキング API

エンドポイント: `/api/highscores`

- `GET`: 上位10件のランキング取得（キャッシュ無効）。詳細が欠落・破損した古いメンバーの削除処理も含む
- `POST`: スコア送信（自己ベスト更新 + 名前更新）

実装ファイル:

- `app/api/highscores/route.ts`

データ管理の概要:

- Sorted Set: `highscores`
- 詳細キー: `detail:user:<anonId>`
- `anonId` 必須（匿名ユーザー同士の衝突回避）

利用する環境変数は `KV_REST_API_URL` と `KV_REST_API_TOKEN` です。値は端末出力やコミットに含めず、検証前に接続先が目的の環境か確認してください。GET でもデータの整理が行われるため、本番接続での確認は読み取りだけとは限りません。

KV 未設定の場合、開発モードは GET で空配列、POST で `skipped: true` を返します。本番モードは 503 です。開発モードの成功レスポンスだけでは、スコア保存を検証できません。

POST のブラウザ側送信には `signature` も含まれますが、現在の API は署名を検証していません。コメントやクライアント側の送信内容だけから、署名認証が実装済みと判断しないでください。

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

Unity 実体の `Assets/WebGLTemplates/YourTemplate/` を、再ビルド後も残すカスタマイズの保存先とします。HTML のほか `TemplateData/` の対応ファイルも確認してください。ローカルの `Unity/` リンクが使えない場合は、上記の実体パスから参照します。

- 変更前にテンプレートと配信側の既存差分を確認する。片方の全文をコピーして、他方にだけある修正を消さない
- 手書きの HTML / CSS / JavaScript の変更を、テンプレートと配信側の対応箇所へ反映する
- Unity のテンプレート変数やビルド時の生成箇所を区別し、単純なバイト一致を要求しない
- 再ビルド前後に差分を確認し、カスタマイズが配信側にも残っていることを確認する
- `public/games/whack-a-devilyagiakyo/index.html` をコミットしようとすると、`.githooks/pre-commit` がテンプレートへの反映を促して停止する（`Unity/` 経由でテンプレートが見つからない環境では停止しない）
- 反映済み、または反映が不要な場合のみ `SKIP_TEMPLATE_CHECK=1 git commit ...` でスキップする

### C# とブラウザの連携

`Assets/Scripts/GameManager.cs` → `Assets/Plugins/WebGL/VideoControl.jslib` → HTML の `window` 関数という経路で、背景動画やスコア送信を呼び出します。名前や引数の変更時はこの経路全体を確認してください。

Editor では外部呼び出しがダミー処理になるため、Editor で正常に動いても WebGL 連携を検証したことにはなりません。

### 圧縮ファイルの配信

現在のランチャーは拡張子に `.br` のない `.data`・`.framework.js`・`.wasm` の URL を要求します。配信側で対応する `.br` ファイルへ rewrite し、`Content-Encoding: br` とファイル種別ごとの `Content-Type` を付けます。

- 開発サーバー: `next.config.ts`（development 時のみ適用）
- Vercel: `vercel.json`

loader・framework・wasm・data の組と URL を揃え、キャッシュ更新も確認してください。`npm run start` は開発専用の rewrite を使わないため、Unity 配信を確認するときは対象サーバーの実際のヘッダーと応答を見ます。

## ローカル開発

依存関係の再現にはロックファイルを使います。すでにセットアップ済みで変更がなければ、インストールを繰り返す必要はありません。

```sh
npm ci
npm run dev
```

`npm ci` の prepare スクリプトは、このリポジトリの Git hooks パスを `.githooks` に設定します。

起動後:

- ポータル: `http://localhost:3000/`
- ゲーム: `http://localhost:3000/games/whack-a-devilyagiakyo/`

実装の確認に必要な開発サーバーは Codex が起動して構いません。既存のサーバーや使用中ポートを確認し、終了するときは自分が起動した処理だけを対象にしてください。

### 検証

CI の実行内容は `.github/workflows/ci.yml` を正とします。現在の CI は Node.js 20 と npm を使用し、以下を実行します。

```sh
npx tsc --noEmit
npm run lint
npm run deadcode
npm run build
```

変更内容に合う確認から始め、必要に応じて CI 相当まで実行してください。現在 `npm test` スクリプトはありません。ESLint は `public/` と `Unity/` を対象外としているので、Lint 成功だけでゲーム内の JavaScript や C# を確認したことにはなりません。

ブラウザ側の変更では、ポータルからゲームを開き、ロード完了と変更した操作・表示を確認します。WebGL の初期化、Console のエラー、ビルドファイルや動画の通信結果も確認してください。入力・動画・音声・スコア送信を変更したときは、その経路を実際に操作し、必要な画面サイズで検証します。

Unity の変更では、実体側でコンパイルと必要なテストを確認し、Web 固有の動作を変えた場合は WebGL ビルドでも確認してください。文書のみの変更にビルドの実行は不要です。

## デプロイ

- ホスティング先: Vercel
- 作業開始時に現在のブランチと既存差分を確認する。`main` への push は `.github/workflows/vercel-deploy.yml` により本番デプロイにつながる
- 公開操作は依頼範囲を確認して行う。ローカルでの確認だけを依頼された場合は、公開まで進めない
- Brotli配信設定: `vercel.json`（Unity Build の `.br` 配信ヘッダー/rewrites）

## PR競合チェック（GitHub Actions）

`main` 向けPRと `main` 更新時に、`.github/workflows/conflict-check.yml` がマージ競合を自動検知します。

- PR更新時: 対象PRブランチに `main` をマージ可能か検証
- `main` 更新時: 既存のオープンPRを再検査
- 競合あり: PRコメントで通知（`<!-- merge-conflict-bot -->` マーカー付き）
- 解消後: 既存の競合通知コメントを自動削除
