# AkyoBox — 開発ガイド

このリポジトリは Next.js のゲームポータルと Unity WebGL の配信側です。共通の会話・作業方針はユーザー設定に任せ、ここではプロジェクト固有の情報を扱います。

## 作業場所

| 対象 | 主なファイル |
|---|---|
| ポータルとゲームへの導線 | `app/page.tsx`、`app/page.module.css` |
| メタデータ・共通設定 | `app/layout.tsx`、`app/manifest.ts` など |
| ランキング API | `app/api/highscores/route.ts` |
| ゲームのブラウザ側 HTML / CSS | `public/games/whack-a-devilyagiakyo/index.html`、`public/games/whack-a-devilyagiakyo/TemplateData/style.css` |
| Unity から生成した配信ファイル | `public/games/whack-a-devilyagiakyo/Build/` |
| 開発時 / Vercel の配信設定 | `next.config.ts` / `vercel.json` |

Unity の実体は外部のローカルプロジェクトです。`Unity/` はジャンクションの場合があるので、リンク先と `ProjectSettings/ProjectVersion.txt` を確認してください。保存場所とテンプレート同期は [README.md](README.md) を参照し、Unity 本体を編集するときは実体側の AGENTS.md も読んでください。Web リポジトリのチェックアウトだけで Unity 全体が揃うとは限りません。

## 変更時に守ること

- トップページはゲームへの入口です。ゲーム進行を変更するときは Unity の C#、ブラウザ側の補助 UI・動画・スコア送信を変更するときは WebGL テンプレートと配信側を確認してください。
- ランチャーの変更は Unity の `Assets/WebGLTemplates/YourTemplate/` と配信側の対応箇所に反映します。既存差分を先に確認し、片方を丸ごとコピーして他方の修正を失わないでください。Unity の生成部分と手書きのカスタマイズを区別します。
- Unity の C# → `Assets/Plugins/WebGL/VideoControl.jslib` → HTML の `window` 関数という連携を保ってください。関数名や引数を変更したら呼び出し元まで確認します。
- `Build/` の loader・framework・wasm・data は同じビルドの組として扱います。圧縮済みバイナリを手編集せず、URL、Brotli のヘッダー、キャッシュ更新を配信設定と合わせてください。
- ランキングは `anonId` 単位で自己ベストを保持します。名前変更、同時送信のロック、匿名 ID の扱いを変える場合は既存 API とブラウザ側の両方を確認してください。
- `GET /api/highscores` にも古いメンバーの削除処理があります。動作確認の前に KV の接続先を確認し、本番データに影響する検証は依頼の範囲に含まれる場合に行ってください。`.env` の値をログやコミットに含めないでください。

## 開発と検証

このディレクトリで実行します。依存関係とスクリプトの正は `package.json`・`package-lock.json`、CI の正は `.github/workflows/` です。

| 目的 | コマンド |
|---|---|
| 初回・ロックファイル変更後の依存関係セットアップ | `npm ci` |
| 開発サーバー | `npm run dev` |
| Lint | `npm run lint` |
| 型チェック | `npx tsc --noEmit` |
| 未使用コード確認 | `npm run deadcode` |
| Web アプリの本番ビルド | `npm run build` |

- 変更内容に応じて上記を選び、PR 前は CI の必要な確認を満たしてください。文書だけの変更にゲームの再ビルドは不要です。現時点で `npm test` スクリプトはありません。
- 実装・修正の確認に必要なローカルサーバーは起動して構いません。既存サーバーを確認し、自分が起動した処理だけを管理してください。
- ブラウザ側の変更は HTTP 経由で `/` と対象ゲームページを確認します。ロード完了、実際の入力、変更した動画・音声・スコア表示、Console と通信エラーを確認し、変更対象に応じて画面サイズも確認してください。
- Unity の変更は対象プロジェクトでコンパイルを確認し、Web 固有の連携は WebGL ビルドで検証してください。Editor の成功だけでブラウザ連携の成功と判断しないでください。
- KV 未設定の開発モードは空ランキングや `skipped: true` を返します。これを保存機能の成功と扱わないでください。

## 作業範囲

- 開始時にブランチと差分を確認し、既存の変更を保ってください。生成物・秘密情報・外部 Unity フォルダを一括でステージしないでください。
- `main` への push は本番 Vercel デプロイにつながります。公開操作は依頼範囲を確認して進めてください。
- 利用可能なツールと対象技術に合うスキルを選んでください。Cursor・Serena 固有の操作や、未導入のスキルを必須にしません。
