# pocket-id-template

Pocket ID（パスキー認証の OIDC プロバイダ）の Docker Compose 汎用テンプレートです。
リバースプロキシ配下での運用を前提とし、設定ファイルと運用手順を含みます。
コントリビュータ・AI エージェント向け規約は [AGENTS.md](AGENTS.md) を参照してください。

## 含まれるもの

| パス | 内容 |
| --- | --- |
| `compose.yaml` | Pocket ID サービス定義（セキュリティ設定込み） |
| `.env.example` | 環境変数テンプレート（値を設定して `.env` として使う） |
| `AGENTS.md` | コントリビュータ・AI エージェント向け規約 |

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

Pocket ID 自体は自動アップデートしません。既定の `compose.yaml` は再現性のため **ダイジェスト固定（`v3@sha256:...`）＋ `pull_policy: missing`** を採用しています。

更新手順：

1. バックアップを取得します（サービス起動中のまま取得できます）。

   ```bash
   (umask 077 && docker compose exec -T pocket-id /app/pocket-id export --path - > pocket-id-export.zip)
   ```

   `pocket-id-export.zip` にはセンシティブなデータが含まれるため、リポジトリ外へ保管し権限を制限してください（`pocket-id-export*.zip` は `.gitignore` の対象にもなっています）。

2. `compose.yaml` のイメージタグ・ダイジェストを更新し、pull して再作成します。

   ```bash
   docker compose pull
   docker compose up -d
   docker compose logs -f pocket-id
   ```

3. ログでマイグレーション完了を確認します（`The database is up to date`）。

メジャーバージョンをまたぐ更新（v2 → v3 等）は専用ガイドに従ってください。
ロールバックはバックアップからの復元のみです（v3 から v2 への自動戻しはありません）。

## 設定の内訳（.env と compose の分担）

Compose の `environment` は `env_file`（`.env`）より優先されます。そのため、下記は `.env` を編集しても反映されません。変更する場合は `compose.yaml` を編集してください。

| 区分 | 項目 |
| --- | --- |
| `.env` で設定する | `ID_HOST`（必須・公開ホスト名）、`ENCRYPTION_KEY`（必須・秘密値）、`EMAIL_LOGIN_CODES` |
| compose で固定 | `APP_URL`（`https://${ID_HOST}` から生成）、`HOST`（コンテナ内bind）/ `PORT` / `ACTORS_HOST` / `ACTORS_PORT`（公開ポートは `127.0.0.1:14111` のみ）、`TRUST_PROXY=127.0.0.1`、`UI_CONFIG_DISABLED`、`ALLOW_USER_SIGNUPS`、`WEBAUTHN_USER_VERIFICATION`、`ALLOW_INSECURE_CALLBACK_URLS`、`ANALYTICS_DISABLED`、`VERSION_CHECK_DISABLED`、`ICON_LIBRARY_URL`、`LOG_QUERY_ARGS` |

ネットワーク前提: bridge ネットワークで公開ポートを `127.0.0.1:14111` に限定します（コンテナ側は全bindでもホスト公開は loopback のみ）。外部公開は同一ホストのリバースプロキシ経由に限定してください。プロキシは公開ポート経由で接続するため、転送ヘッダを信頼する場合は `TRUST_PROXY` にブリッジのゲートウェイを含めてください（既定は信頼しません）。

## ライセンス

[AGPL-3.0-or-later](./LICENSE)
