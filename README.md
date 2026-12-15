# pocket-id-template

Pocket ID（パスキー認証の OIDC プロバイダ）の Docker Compose 汎用テンプレートです。
リバースプロキシ配下での運用を前提とし、設定ファイルと運用手順を含みます。

## 含まれるもの

| パス | 内容 |
| --- | --- |
| `compose.yaml` | Pocket ID サービス定義（セキュリティ設定込み） |
| `.env.example` | 環境変数テンプレート（値を設定して `.env` として使う） |

## セットアップ手順

1. `.env.example` を `.env` へコピーし、`ID_HOST` と `ENCRYPTION_KEY` を設定します。
   `ENCRYPTION_KEY` は最低16文字の秘密値です（生成例: `openssl rand -base64 32`）。
   一度設定したら変更しないでください（設定の復号に使われます）。
   コピー直後に `chmod 600 .env` で権限を制限してください。`ENCRYPTION_KEY` が空のままでは compose が起動時にエラーで止まります（fail-fast）。
2. データ用ディレクトリを作成します。

   ```bash
   mkdir -p data cache
   ```

   compose の `user: "1000:1000"` に所有者を揃えてください（例: `sudo chown -R 1000:1000 data cache`。UIDを変更する場合は compose の user も同期してください）。

3. 起動します。

   ```bash
   docker compose up -d
   docker compose logs -f pocket-id
   ```

4. 初回起動時にデータベースが初期化されます。Web UI で管理者アカウントを作成し、
   パスキーを登録します。

## OAuth クライアント（サービス認証）の登録

サービスから Pocket ID 管理 API を呼ぶ場合は、API キーではなく
OAuth トークン（client credentials grant）を使うことを推奨します。

1. 管理画面で OIDC クライアントを作成し、シークレットを発行します。
2. 必要な権限を付与します。Pocket ID API（resource: `https://<ID_HOST>/api`）に対して、
   クライアント自身のアクセス（clientAccess）を有効化し、必要な権限のみを付与します。
   例: `users:read`、`clients:read`、`audit-logs:read`、`config:read`
3. サービス側はクライアントIDとシークレットでトークンを取得します。

   ```bash
   curl -X POST -u "$CLIENT_ID:$CLIENT_SECRET" \
     -d grant_type=client_credentials \
     -d resource="https://${ID_HOST}/api" \
     "https://${ID_HOST}/api/oidc/token"
   ```

   取得した `access_token` を `Authorization: Bearer <token>` ヘッダで送信します。
   `resource` を省略すると権限なしのトークンになる点に注意してください。

## 更新とバックアップ

Pocket ID 自体は自動アップデートしません。更新はイメージタグの戦略で制御します：

- `v3`: すべての v3 リリースを取得します（メジャーは取得しません）
- `v3.1.0` のように明記すると、そのリリースに固定されます

更新手順：

1. バックアップを取得します（サービス起動中のまま取得できます）。

   ```bash
   docker compose exec pocket-id /app/pocket-id export --path - > pocket-id-export.zip
   ```

   `pocket-id-export.zip` にはセンシティブなデータが含まれるため、リポジトリ外へ保管し権限を制限してください（`.gitignore` の対象にもなっています）。

2. イメージを pull して再作成します。

   ```bash
   docker compose pull
   docker compose up -d
   docker compose logs -f pocket-id
   ```

3. ログでマイグレーション完了を確認します（`The database is up to date`）。

メジャーバージョンをまたぐ更新（v2 → v3 等）は専用ガイドに従ってください。
ロールバックはバックアップからの復元のみです（v3 から v2 への自動戻しはありません）。

## ライセンス

[AGPL-3.0-or-later](./LICENSE)
