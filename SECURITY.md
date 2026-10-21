# セキュリティについて

## 公開しているもの

- `docs/` を GitHub Pages で公開しています。動画の一覧は静的データ（`data.js`）で、管理者が Firebase（Firestore）で上書きした項目だけを読み込みます。
- `docs/firebase-config.js` の `apiKey` は Firebase の Web アプリ用の識別子で、秘密の鍵ではありません。書き込みの可否は `firestore.rules` で決まります（読み取りは誰でも、書き込みは確認済みの管理者アカウントだけ）。

## 実施している対策

- 画面に表示する値はすべてエスケープしてから HTML に入れています（Firestore の上書き値を含む）。
- 外部フォームの URL は `https://` のものだけを開きます。
- 各ページに Content-Security-Policy を設定し、読み込めるスクリプトを自サイトと Firebase（gstatic.com）・Google ログインに限っています。
- `firestore.rules` は、指定した 2 つのコレクション以外の読み書きをすべて拒否します。

## 管理者が行うこと（コードでは設定できないもの）

1. Google Cloud コンソール →「API とサービス」→「認証情報」で、この API キーに **HTTP リファラーの制限**（`hm-cmed.github.io/*` と `cinemed-ai.firebaseapp.com/*`）をかけてください。
2. `firestore.rules` を変更したときは、Firebase コンソールまたは `firebase deploy --only firestore:rules` で反映してください（GitHub に置くだけでは反映されません）。
3. Firebase Authentication の「承認済みドメイン」には、実際に使うドメインだけを残してください。

## 問題を見つけたとき

公開の Issue には書かず、レポジトリ管理者に直接ご連絡ください。
