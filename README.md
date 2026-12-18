# シオン 制作室 Ver.0.3 — クラウド同期版

## はじめに
このZIPを解凍し、中の `public`、`functions`、`setup`、README をそのまま新しい非公開GitHubリポジトリに置きます。既存のゲーム用リポジトリには上書きしないでください。

### 1. GitHubとPages
1. GitHubで `shion-editor`（Private）を作成。解凍したフォルダの中身をアップロードし、mainへコミット。
2. Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git（表示名は時期により異なる）。上のリポジトリを選択。
3. Production branch: main、Framework preset: None、Build command: 空欄、Build output directory: `public`、Root directory: 空欄（リポジトリルート）。Deploy。
4. Pagesプロジェクトの Custom domains に `shion-editor.lanchangame.com` を追加。DNSを先に手動作成する必要はありません。既存サイトと同じドメイン配下の別サブドメインです。

### 2. D1データベース
1. Dashboard → Storage & databases → D1 SQL Database（または D1）→ Create database。名前 `shion-editor-db`。
2. 作成したDBの Console で `setup/schema.sql` のSQLを実行（1文）。
3. Pagesプロジェクト → Settings → Bindings → Add → D1 database。Variable name: **DB**、Database: `shion-editor-db`。Productionに設定。Previewは本番DBに接続しない。

### 3. 自分だけがアクセスできるようにする（原稿を入れる前に必須）
1. Cloudflare Zero Trust（Cloudflare One）を開き、未設定ならチームを作成。チームドメイン `https://<チーム名>.cloudflareaccess.com` を控える。
2. Access controls → Applications → Add application → Self-hosted（画面により Self-hosted and private）。公開ホスト名 `shion-editor.lanchangame.com` をアプリに追加。全パスを保護。
3. Allow policy → Include: Emails → 自分のメールアドレス1件のみ。Everyone、Bypassは使わない。ログイン方法に One-time PIN（メール認証）を許可。Application Audience (AUD) tagを控える。
4. Pagesの `pages.dev` 本番URLとプレビューURLもAccessで保護する。下記のKnown issuesを参照。APIは正規のEDITOR_HOST以外を拒否するため、別URLから原稿を操作できない。別URLの静的な試作画面には本物の原稿を入れない。
5. Pages → Settings → Variables and Secrets → Productionに以下を追加。

| 変数 | 設定値 |
|---|---|
| EDITOR_HOST | `shion-editor.lanchangame.com` （httpsなし） |
| ACCESS_TEAM_DOMAIN | `https://<チーム名>.cloudflareaccess.com` |
| ACCESS_AUD | 上記の制作室用AccessアプリのAUDタグ |
| OWNER_EMAIL | 自分のメールアドレス（Access policyと同じ） |

※ APIはAccess JWTの署名・発行元・AUD・有効期限・メール・ホストを検証。設定が欠けている場合も拒否。値はHTMLやGitHubに書かない。
6. Pagesの最新デプロイを再デプロイ（Retry deployment、またはmainに新規コミット）。設定変更を反映する。
7. ログアウト状態・プライベートブラウズで制作室URLを開き、認証を求められることを確認。自分のメールに届くPINでログイン。URL末尾 `/api/draft` がJSON（初期なら `{"revision":0,"payload":null}`）を返すことを確認。別のメールではアクセスできないことを確認。認証が未設定の状態で本番原稿を書き始めない。

### 4. スマホ・PCで使う
同じ **正規のカスタムドメイン** を使う。iPhoneではSafari→共有→ホーム画面に追加。タイトル→制作室。
- 初回に旧版の原稿がある場合は、旧版の「編集データを保存」でJSONを出して、新制作室の「編集データを読み込む」から取り込む（ドメインが違うと端末内データは引き継がれません）。先にバックアップを取る。
- 入力時に端末保存。入力停止約2秒後に同期。制作室を開いた時・画面復帰時・接続回復時・表示中30秒ごとにも同期。
- 端末を切り替える前に「クラウド同期済み」を確認。必要なら「今すぐ同期」。同期中にアプリを閉じると未送信の可能性があります。
- オフラインではすでに開いている画面で執筆可能。再読み込みや未起動時のオフライン利用は非対応。端末保存失敗時はJSON出力で保護。
- 競合時は自動で上書きしない。まず端末版をJSONで出力。クラウド版を採用、または端末版を新しいクラウド版として保存。自動マージはありません。クラウド版採用時の旧端末版は復旧用コピーにも保存。
- 変更履歴は直近100版（保存ごとに1版）。古い版は順次削除。復元は新しい版として扱う。ローカル復旧用コピーは直近1件。
- 原稿データの上限は約1.5MB/リクエスト（D1の行サイズ上限に配慮）。画像・音楽そのものは同期しない。長編で上限に達する前に分割方式への改修が必要。
- 同じ端末では制作室を複数タブで同時編集しない。端末内保存が共有されるため。端末内データはブラウザの設定、容量不足、データ消去等で失われる可能性あり。
- 週に一度など、編集データJSONを別の場所にもバックアップ。D1履歴だけでは完全な保全になりません。

### 5. ゲーム公開
制作室で「公開用HTML」を出力。本文の検証が通った場合のみ書き出せます。公開用HTMLには同期用スクリプト・制作室入口・メモ・履歴は入りません。ただしゲームに組み込むシナリオJSON（未プレイ分やネタバレも含む）は含まれます。画像や音楽は別途配置。別の公開用リポジトリ・Pagesプロジェクト（例: shion.lanchangame.com）へ配置。完成版だけを夢現・itch.ioに登録。

### トラブル時
- 403: Accessの認証/AUD/チームドメイン/メール/EDITOR_HOST を確認。認証セッション切れなら原稿をバックアップしてから再ログイン。
- 503: D1バインディング名DB、SQL実行、再デプロイを確認。
- JSONでない応答/404: Pages Functionsの配置、出力ディレクトリ、再デプロイを確認。Git連携が必要（ダッシュボードのZIP直接アップロードではFunctions非対応）。
- 同期できない状態でも端末原稿を保持し続ける。安易にブラウザのデータを削除しない。

## 公式資料
- Pages Git連携: https://developers.cloudflare.com/pages/get-started/git-integration/
- Pages Functions: https://developers.cloudflare.com/pages/functions/get-started/
- D1 binding: https://developers.cloudflare.com/pages/functions/bindings/
- D1 SQL: https://developers.cloudflare.com/d1/sql-api/sql-statements/
- Access: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/
- Access JWT: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/
- pages.dev保護: https://developers.cloudflare.com/pages/platform/known-issues/
