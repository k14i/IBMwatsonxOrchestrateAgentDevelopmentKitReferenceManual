# FAQ

## Q1: ADK のインストールに失敗した場合は？
A: まず前提を確認してください。

- Python は **3.11〜3.13**（`>=3.11, <3.14`）  
- Docker Compose が使える Docker エンジン（推奨: Rancher Desktop / Colima）
- `pip install --upgrade ibm-watsonx-orchestrate` が成功すること

確認コマンド:
```bash
python --version
docker ps
orchestrate --version
orchestrate --help
```

---

## Q2: `orchestrate server start` で認証系エラーが出ます。
A: `.env` の必須項目不足が典型です。利用ソース別に確認してください。

- `WO_DEVELOPER_EDITION_SOURCE=myibm` 系: `WO_ENTITLEMENT_KEY` が必要
- `WO_DEVELOPER_EDITION_SOURCE=orchestrate` 系: `WO_INSTANCE` と `WO_API_KEY` が必要（`wxo-level-4/env` もこの形式）
- `WO_DEVELOPER_EDITION_SKIP_LOGIN=true` は、イメージを未取得の状態だと失敗要因になります

---

## Q3: エージェントが期待通りに動作しません。
A: 依存物の import 順序を確認してください。

1. `orchestrate env activate local`
2. `orchestrate tools import ...`（必要なら）
3. `orchestrate knowledge-bases import ...`（必要なら）
4. `orchestrate agents import ...`
5. `orchestrate chat start`

ログ確認:
```bash
orchestrate server logs
orchestrate server logs --name <container-name>
```

---

## Q4: デバッグモードはどう有効化しますか？
A: `orchestrate settings` ではなく、**グローバル `--debug`** を使います。

```bash
orchestrate --debug server start -e .env
orchestrate --debug agents import -f agent.yaml
```

---

## Q5: ナレッジベースのインポートに失敗します。
A: `knowledge-bases import -f` は **PDF 直指定ではなく、YAML/JSON/Python の定義ファイル**を受け取ります。

正しい例:
```bash
orchestrate knowledge-bases import -f knowledge_base/ibm_knowledge_base.yaml
```

---

## Q6: KB 作成後に反映状態を確認したいです。
A: `status` を使ってください。ドキュメント取り込み型ではインデックス作成に時間がかかる場合があります。

```bash
orchestrate knowledge-bases list
orchestrate knowledge-bases status -n ibm_knowledge_base
```

---

## Q7: エージェント側の KB フィールド名は `knowledge_bases` ですか？
A: サンプルと実装上は **`knowledge_base`（単数キー）** です。

```yaml
knowledge_base:
  - ibm_knowledge_base
```

---

## Q8: チャネル統合で認証エラーが出ます。
A: 各チャネル YAML の必須項目と `.env` 名を一致させてください。

- Teams: `app_id`, `app_password`, `teams_tenant_id`
- Slack: `channel: byo_slack`、`client_id`, `client_secret`, `signing_secret`, `teams[].bot_access_token`
- Twilio WhatsApp: `account_sid`, `twilio_authentication_token`
- Genesys Bot Connector: `client_id`, `client_secret`, `verification_token`, `bot_connector_id`, `api_url`

---

## Q9: チャネルを作れない（ローカルで弾かれる）ことがあります。
A: 実装上、ローカル開発ではチャネル authoring が既定でブロックされます。  
必要なら `--enable-developer-mode`（または `WXO_DEV_ONLY_ENABLE_LOCAL`）を使います。

---

## Q10: `orchestrate agents deploy -n ... --channel ...` が動きません。
A: チャネル紐づけは `agents deploy` ではなく `channels import` / `phone attach` です。

```bash
orchestrate channels import --agent-name channel_agent --env draft -f channels/teams_example.yaml
```

Genesys Audio Connector（電話）は:
```bash
orchestrate phone import -f phone/genesys_audio_connector_example.yaml
orchestrate phone attach --name production_phone_channel --agent-name channel_agent --env draft
```

---

## Q11: `orchestrate logs -f` が動きません。
A: 現行 CLI は `orchestrate server logs` を使います。

```bash
orchestrate server logs
orchestrate server logs --name wxo-server-db
```

---

## Q12: `ibm_knowledge` サンプルが動かない（PDF が見つからない）です。
A: サンプルは Git LFS 前提です。

```bash
git lfs install
```

その後、`IBM_wikipedia.pdf` / `history_of_ibm.pdf` が取得済みか確認してください。

---

## Q13: サンプルをそのまま実行して失敗します。
A: サンプルには差分や誤記が含まれる場合があります。  
失敗時は README と YAML/スクリプトの参照ファイル名・環境変数名が一致しているかを優先確認してください。


<!--
# FAQ

## Q1: ADK のインストールに失敗した場合は？
A: Python バージョンと Docker の設定を確認し、公式ドキュメントのトラブルシューティングセクションを参照してください。

## Q2: エージェントが期待通りに動作しません。
A: ツールのログを確認し、必要に応じて `orchestrate settings` でデバッグモードを有効にします。

## Q3: ナレッジベースのインポートが失敗します。
A: ファイル形式（PDF/JSON）と文字エンコーディングを確認し、`orchestrate knowledge-bases import` コマンドのオンドションを調整してください。

## Q4: チャネル統合で認証エラーが出ます。
A: 各チャネル（Teams、Slack、Twilio 等）の `.env` 設定が正しいか、必要なスコップや API キーが有効か確認してください。

（必要に応じて質問を追加）
-->
