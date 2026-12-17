# mizu chat

Node.js 18+ が必要です。

```bash
npm install
npm start
```
http://localhost:3000 を開いてください。

Render: Build Command=`npm install` / Start Command=`npm start`。
GitHubには `public` フォルダごと、`server.js`、`package.json` を配置してください。

注意: ルーム・パスワード・履歴はサーバーのメモリ上だけに保存されます。全員退出またはサーバー再起動で消えます。本番公開には永続ストレージ、強固な認証、レート制限等が必要です。画像は最大4MBです。
