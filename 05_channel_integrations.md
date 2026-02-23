# チャネル統合

このドキュメントは、以下 2 つのリポジトリにある実装・README・サンプル設定のみを根拠に、チャネル統合手順を整理したものです。

- https://github.com/IBM/ibm-watsonx-orchestrate-adk
- https://github.com/IBM/wxo-level-4

> 注: チャネル統合サンプルは主に `ibm-watsonx-orchestrate-adk/examples/channel-integrations/` にあります。  
> `wxo-level-4` 側には本章対象のチャネル統合サンプルは含まれていません。

## 共通事項（最初に確認）

- チャネル設定は `orchestrate channels import`（Genesys Audio Connector は `orchestrate phone import`）で登録します。
- エージェントへの紐づけは、チャネルなら `--agent-name` と `--env`、電話チャネルなら `phone attach` を使います。
- `channels import` / `phone import` は YAML / JSON / Python ファイルを受け付けます。
- `webchat` は通常チャネル API で作成せず、`orchestrate channels webchat embed` を使います。
- ローカル開発環境ではチャネル/電話チャネル authoring が既定でブロックされます（`--enable-developer-mode` または `WXO_DEV_ONLY_ENABLE_LOCAL` で回避可、ただし非推奨）。

確認コマンド:
```bash
orchestrate channels list
orchestrate phone list
```

---

## Microsoft Teams

参照サンプル:
- `examples/channel-integrations/teams_channel/readme.md`
- `examples/channel-integrations/teams_channel/channels/teams_example.yaml`

### 前提条件
- Microsoft 365 (Teams) アカウント
- Azure Bot 登録に必要な Azure アカウント
- Bot 登録済み（App ID / App Password / Tenant ID）

### `.env` 例
```dotenv
TEAMS_APP_ID=your_application_id
TEAMS_APP_PASSWORD=your_app_password
TEAMS_TENANT_ID=your_tenant_id
```

### 設定と登録
```bash
orchestrate agents import -f examples/channel-integrations/teams_channel/agents/channel_agent.yaml

orchestrate channels import \
  --agent-name channel_agent \
  --env draft \
  --file examples/channel-integrations/teams_channel/channels/teams_example.yaml
```

Teams チャネル設定の主フィールド:
- `channel: teams`
- `app_id`
- `app_password`
- `teams_tenant_id`（任意）

---

## Slack

参照サンプル:
- `examples/channel-integrations/slack_channel/readme.md`
- `examples/channel-integrations/slack_channel/channels/slack_example.yaml`

### 前提条件
- Slack workspace 管理権限
- Slack App 作成（https://api.slack.com/apps）

### スコープ（サンプルコメント記載）
- `app_mentions:read`
- `chat:write`
- `im:history`
- `im:write`
- `users.profile:read`

### `.env` 例
```dotenv
SLACK_CLIENT_ID=your_client_id
SLACK_CLIENT_SECRET=your_client_secret
SLACK_SIGNING_SECRET=your_signing_secret
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_TEAM_ID=your_team_id
```

### 設定と登録
```bash
orchestrate agents import -f examples/channel-integrations/slack_channel/agents/channel_agent.yaml

orchestrate channels import \
  --agent-name channel_agent \
  --env draft \
  --file examples/channel-integrations/slack_channel/channels/slack_example.yaml
```

Slack チャネル設定の主フィールド:
- `channel: byo_slack`
- `client_id`
- `client_secret`
- `signing_secret`
- `teams[].id`
- `teams[].bot_access_token`

> 注意: `examples/channel-integrations/slack_channel/import_all.sh` は現在 `twilio_whatsapp_example.yaml` を参照しており、実行時は `slack_example.yaml` を指定するのが整合的です。

---

## Twilio WhatsApp

参照サンプル:
- `examples/channel-integrations/twilio_whatsapp_channel/readme.md`
- `examples/channel-integrations/twilio_whatsapp_channel/channels/twilio_whatsapp_example.yaml`

### 前提条件
- Twilio アカウント
- Twilio 側で WhatsApp Messaging 設定済み
- 認証情報（Account SID / Auth Token）

### `.env` 例
```dotenv
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
```

### 設定と登録
```bash
orchestrate agents import -f examples/channel-integrations/twilio_whatsapp_channel/agents/channel_agent.yaml

orchestrate channels import \
  --agent-name channel_agent \
  --env draft \
  --file examples/channel-integrations/twilio_whatsapp_channel/channels/twilio_whatsapp_example.yaml
```

Twilio WhatsApp 設定の主フィールド:
- `channel: twilio_whatsapp`
- `account_sid`
- `twilio_authentication_token`

> サンプルでは `TWILIO_WHATSAPP_NUMBER` は使っていません。  
> `channels import` 実行後に出力される Event URL を Twilio 側 Webhook 設定に反映します。

---

## Genesys Bot Connector（テキスト）

参照サンプル:
- `examples/channel-integrations/genesys_bot_connector_channel/readme.md`
- `examples/channel-integrations/genesys_bot_connector_channel/channels/genesys_bot_connector_example.yaml`

### 前提条件
- Genesys Cloud アカウント
- Bot Connector integration
- OAuth クレデンシャル

### `.env` 例（README 準拠）
```dotenv
GENESYS_BOT_CLIENT_ID=your_client_id
GENESYS_BOT_CLIENT_SECRET=your_client_secret
GENESYS_BOT_VERIFICATION_TOKEN=your_verification_token
GENESYS_BOT_CONNECTOR_ID=your_bot_connector_id
GENESYS_API_URL=https://api.mypurecloud.com
```

### 設定と登録
```bash
orchestrate tools import \
  -k python \
  -f examples/channel-integrations/genesys_bot_connector_channel/tools/genesys_tools.py \
  -r examples/channel-integrations/genesys_bot_connector_channel/tools/requirements.txt

orchestrate agents import \
  -f examples/channel-integrations/genesys_bot_connector_channel/agents/channel_agent.yaml

orchestrate channels import \
  --agent-name channel_agent \
  --env draft \
  --file examples/channel-integrations/genesys_bot_connector_channel/channels/genesys_bot_connector_example.yaml
```

Genesys Bot Connector 設定の主フィールド:
- `channel: genesys_bot_connector`
- `client_id`
- `client_secret`
- `verification_token`
- `bot_connector_id`
- `api_url`

> 注意: YAML サンプル内の `bot_connector_id: ${ENESYS_BOT_CONNECTOR_ID}` は変数名がずれているため、`GENESYS_BOT_CONNECTOR_ID` に合わせる運用が安全です。

---

## Genesys Audio Connector（電話チャネル）

参照サンプル:
- `examples/channel-integrations/genesys_audio_connector_phone_channel/readme.md`
- `examples/channel-integrations/genesys_audio_connector_phone_channel/phone/genesys_audio_connector_example.yaml`

### 重要
Genesys Audio Connector は `channels` ではなく **`phone`** コマンド系で扱います。

### 前提条件
- Genesys Cloud Audio Connector integration
- API Key / Client Secret（サンプルでは user-generated）
- Client Secret は Base64 エンコードを前提

### `.env` 例
```dotenv
GENESYS_API_KEY=your_api_key
GENESYS_CLIENT_SECRET=your_base64_encoded_client_secret
```

### 設定と登録
```bash
orchestrate tools import \
  -k python \
  -f examples/channel-integrations/genesys_audio_connector_phone_channel/tools/genesys_tools.py \
  -r examples/channel-integrations/genesys_audio_connector_phone_channel/tools/requirements.txt

orchestrate voice-configs import \
  -f examples/channel-integrations/genesys_audio_connector_phone_channel/voice/voice_example.yaml

orchestrate agents import \
  -f examples/channel-integrations/genesys_audio_connector_phone_channel/agents/channel_agent.yaml

orchestrate phone import \
  -f examples/channel-integrations/genesys_audio_connector_phone_channel/phone/genesys_audio_connector_example.yaml

orchestrate phone attach \
  --name production_phone_channel \
  --agent-name channel_agent \
  --env draft
```

電話チャネル設定の主フィールド:
- `kind: phone`
- `service_provider: genesys_audio_connector`
- `security.api_key`
- `security.client_secret`

> 補足: `phone import` / `phone create` 側には、Genesys Audio Connector の `security` が不足している場合に資格情報を自動生成する実装があります。  
> ただしサンプル運用では `.env` で明示設定する前提です。

---

## 検証コマンド

```bash
# チャネル種別確認
orchestrate channels list

# agent + env に紐づいたチャネル確認
orchestrate channels list-channels --agent-name channel_agent --env draft

# 電話チャネル設定確認
orchestrate phone list-configs

# 電話チャネルのアタッチ確認
orchestrate phone list-attachments --name production_phone_channel
```

---

## よくあるハマりどころ

- `orchestrate agents deploy -n ... --channel ...` はサンプル実装にありません。  
  チャネル紐づけは `orchestrate channels import --agent-name ... --env ...` を使います。
- ローカル環境で `channels` / `phone` 操作が失敗する場合、ローカル authoring ブロックの可能性があります。
- `--env live` でチャネル登録する場合、対象 agent が live 環境に存在している必要があります（必要に応じて `orchestrate agents deploy -n <agent>`）。
- デバッグ時は `orchestrate --debug <command>` を使用します。

---

## 参考リンク

- ADK 本体: https://github.com/IBM/ibm-watsonx-orchestrate-adk
- L4 サンプル: https://github.com/IBM/wxo-level-4
- サンプル配置: `examples/channel-integrations/`


<!--
# チャネル統合

このドキュメントでは、**watsonx Orchestrate ADK** がサポートする主要なチャネル（Microsoft Teams、Slack、Twilio WhatsApp、Genesys）について、セットアップ手順とサンプル構成を詳述します。各チャネルは `examples/channel-integrations/` 配下に README があり、本ドキュメントはそれらを日本語化し、追加のベストプラクティスを提供します。

## Microsoft Teams

### 前提条件
- Microsoft 365 アカウント（管理者権限）
- Azure サブスクリプションと Azure Bot Service の作成権限
- Bot Framework のアプリ登録（App ID と App Password が必要）

### セットアップ手順
1. **Azure ポータルで Bot 登録**
   - 「Bot Channels Registration」リソースを作成し、`Messaging endpoint` に `https://<your-domain>/api/teams/messages` を設定。
   - 「Configuration」タブで `Microsoft App ID` と `App password` を取得。
2. **.env ファイルに認証情報を設定**
   ```dotenv
   TEAMS_APP_ID=your_application_id
   TEAMS_APP_PASSWORD=your_app_password
   TEAMS_TENANT_ID=your_tenant_id
   ```
3. **Bot の権限設定**
   - Azure ポータルの「API permissions」から `Chat.ReadWrite`、`ChannelMessage.Send` など必要なスコープを追加し、管理者が同意。
4. **Teams アプリのパッケージ作成**
   - `manifest.json` に Bot の App ID を記載し、`manifest.zip` を作成。
   - Teams 管理センターでカスタムアプリとしてアップロードし、テナントにインストール。
5. **エージェントのデプロイ**
   ```bash
   orchestrate agents create -f examples/channel-integrations/teams_channel/agent.yaml
   orchestrate agents deploy -n teams_agent --channel teams
   ```
6. **テスト**: Teams のチャネルでメッセージを送信し、エージェントが応答することを確認。

### トラブルシューティング
- **認証エラー**: `.env` の `TEAMS_APP_ID`、`TEAMS_APP_PASSWORD`、`TEAMS_TENANT_ID` が正しいか確認。
- **メッセージが届かない**: Bot の `Messaging endpoint` が外部からアクセス可能か（HTTPS、ポート開放）を確認。
- **権限不足**: Azure ポータルで追加したスコープが管理者に承認されているか確認。

## Slack

### 前提条件
- Slack ワークスペースの管理者権限
- Slack アプリ作成権限（https://api.slack.com/apps）

### セットアップ手順
1. **Slack アプリ作成**
   - 「OAuth & Permissions」タブで以下のスコープを追加:
     - `chat:write`
     - `channels:read`
     - `channels:join`
     - `app_mentions:read`
   - 「Install App to Workspace」ボタンでインストールし、`Client ID`、`Client Secret`、`Signing Secret`、`Bot User OAuth Token` を取得。
2. **.env に設定**
   ```dotenv
   SLACK_CLIENT_ID=your_client_id
   SLACK_CLIENT_SECRET=your_client_secret
   SLACK_SIGNING_SECRET=your_signing_secret
   SLACK_BOT_TOKEN=xoxb-your-bot-token
   SLACK_TEAM_ID=your_team_id
   ```
3. **イベントサブスクリプション**
   - 「Event Subscriptions」タブで `Request URL` に `https://<your-domain>/api/slack/events` を設定し、`message.im`、`app_mention` などのイベントを有効化。
4. **エージェントのデプロイ**
   ```bash
   orchestrate agents create -f examples/channel-integrations/slack_channel/agent.yaml
   orchestrate agents deploy -n slack_agent --channel slack
   ```
5. **テスト**: Slack の DM またはチャンネルで `@your_bot` にメンションし、応答を確認。

### トラブルシューティング
- **署名検証失敗**: `.env` の `SLACK_SIGNING_SECRET` が正しいか確認。
- **イベントが届かない**: `Request URL` が外部からアクセス可能か、HTTPS 証明書が有効か確認。
- **権限エラー**: 必要なスコープがすべて付与され、再インストールが行われているか確認。

## Twilio WhatsApp（簡易概要）

### 前提条件
- Twilio アカウントと WhatsApp ビジネスプロファイル
- Twilio コンソールで WhatsApp サンドボックスを有効化

### 設定手順
1. **Twilio コンソールでサンドボックス有効化**
   - `ACCOUNT SID`、`AUTH TOKEN`、`WhatsApp Number` を取得。
2. **.env に設定**
   ```dotenv
   TWILIO_ACCOUNT_SID=your_account_sid
   TWILIO_AUTH_TOKEN=your_auth_token
   TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
   ```
3. **エージェントデプロイ**
   ```bash
   orchestrate agents create -f examples/channel-integrations/twilio_whatsapp_channel/agent.yaml
   orchestrate agents deploy -n whatsapp_agent --channel whatsapp
   ```
4. **テスト**: サンドボックスの WhatsApp 番号にメッセージを送信し、エージェントが応答することを確認。

### トラブルシューティング
- **認証エラー**: `TWILIO_ACCOUNT_SID` と `TWILIO_AUTH_TOKEN` が正しいか確認。
- **メッセージ未送信**: Twilio コンソールのサンドボックス設定で `From` 番号が正しいか確認。

## Genesys（Bot Connector / Audio Connector）

### 前提条件
- Genesys Cloud アカウント（管理者権限）
- Bot Connector と Audio Connector の有効化（Genesys Marketplace）

### 設定手順（概要）
1. **Genesys Cloud で Bot Connector 作成**
   - `Integration` → `Bot Connector` → `Create Bot` で `Bot ID` と `Secret` を取得。
2. **Audio Connector 設定**（音声通話の場合）
   - `Integration` → `Audio Connector` → `Create Integration` で `Client ID`、`Client Secret` を取得。
3. **.env に設定**
   ```dotenv
   GENESYS_BOT_ID=your_bot_id
   GENESYS_BOT_SECRET=your_bot_secret
   GENESYS_AUDIO_CLIENT_ID=your_client_id
   GENESYS_AUDIO_CLIENT_SECRET=your_client_secret
   ```
4. **エージェントデプロイ**
   ```bash
   orchestrate agents create -f examples/channel-integrations/genesys_bot_connector_channel/agent.yaml
   orchestrate agents deploy -n genesys_bot --channel genesys
   ```
5. **テスト**: Genesys のテストコンソールから Bot にメッセージを送信し、応答を確認。

### トラブルシューティング
- **認証失敗**: `.env` の Genesys ID/Secret が正しいか確認。
- **接続エラー**: Genesys のネットワークポリシーで外部エンドポイントが許可されているか確認。

## 共通ベストプラクティス
- **環境変数は .env に一元管理**し、`docker compose` 起動時に自動ロード。
- **HTTPS エンドポイント**は必須。ローカル開発時は ngrok などでトンネリングし、外部からアクセス可能にする。
- **権限・スコープは最小限**に設定し、必要に応じて段階的に追加。
- **ログレベルを DEBUG に設定**し、`orchestrate logs -f <service>` でリアルタイムにデバッグ情報を取得。
- **テストは自動化**し、CI パイプラインで `orchestrate agents test` を実行。

## 参考リンク
- Microsoft Teams 開発者ドキュメント: https://learn.microsoft.com/en-us/microsoftteams/platform/
- Slack API ドキュメント: https://api.slack.com/
- Twilio WhatsApp ガイド: https://www.twilio.com/docs/whatsapp
- Genesys Cloud Integration: https://developer.genesys.cloud/
- 各サンプルの README: `examples/channel-integrations/<channel>/readme.md`
-->
