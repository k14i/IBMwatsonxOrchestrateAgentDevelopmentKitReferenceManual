# API リファレンス

この章では、`ibm-watsonx-orchestrate-adk` と `wxo-level-4` の内容に基づき、Python クライアント API と CLI コマンドの実装ベース仕様を整理します。

## Python クライアント

### 初期化と認証

`client` パッケージは次の2パターンで利用できます。

1. `orchestrate env activate ...` 済みの環境を使う（CLI設定を再利用）
2. `Credentials` と `Client` を直接使って明示的に初期化する

```python
from ibm_watsonx_orchestrate.client.utils import instantiate_client
from ibm_watsonx_orchestrate.client.agents.agent_client import AgentClient

# 事前に: orchestrate env activate <env-name>
agent_client = instantiate_client(AgentClient)
agents = agent_client.get()
print(len(agents))
```

```python
from ibm_watsonx_orchestrate.client.credentials import Credentials
from ibm_watsonx_orchestrate.client.client import Client

creds = Credentials(
    url="https://<your-instance-url>",
    api_key="<your-api-key>",
)
client = Client(creds)
print(client.token)  # 取得済みアクセストークン
```

### 主要クライアントと代表メソッド

| クライアント | 主用途 | 代表メソッド |
|---|---|---|
| `AgentClient` | ネイティブエージェント管理 | `create`, `get`, `update`, `delete`, `deploy`, `undeploy`, `get_draft_by_name` |
| `ExternalAgentClient` | 外部エージェント管理 | `create`, `get`, `update`, `delete` |
| `AssistantAgentClient` | Assistantエージェント管理 | `create`, `get`, `update`, `delete` |
| `ToolClient` | ツール管理 | `create`, `get`, `update`, `delete`, `upload_tools_artifact`, `download_tools_artifact` |
| `ToolKitClient` | MCPツールキット管理 | `create_toolkit`, `upload`, `list_tools`, `delete` |
| `KnowledgeBaseClient` | ナレッジベース管理 | `create`, `create_built_in`, `get`, `get_by_name`, `status`, `update`, `delete` |
| `RunClient` | 実行(run)作成と状態取得 | `create_run`, `get_run_status`, `wait_for_run_completion` |
| `ThreadsClient` | スレッド/メッセージ/ログ取得 | `get_all_threads`, `get_thread_messages`, `get_logs_by_log_id` |
| `ConnectionsClient` | 接続設定・資格情報管理 | `create`, `list`, `create_config`, `set/get/delete credentials` |
| `ChannelsClient` | チャネルCRUD | `create`, `update`, `get`, `list`, `delete` |
| `PhoneClient` | Phone設定CRUD/番号管理 | `create_phone_channel`, `attach_agents_to_phone_channel`, `add_phone_number` |
| `ModelsClient` | モデル管理 | `create`, `update`, `delete`, `list` |
| `ModelPoliciesClient` | モデルポリシー管理 | `create`, `update`, `delete`, `list` |
| `VoiceConfigurationsClient` | 音声設定管理 | `create`, `update`, `get_by_id`, `get_by_name`, `delete`, `list` |
| `AnalyticsLLMClient` | 観測設定（Langfuse） | `get`, `update`, `delete` |
| `AgentBuilderClient` / `CPEClient` | AI Builder/CPE 連携 | `submit_chat`, `submit_chat_with_agent_architect`, `submit_refine_agent_with_chats` |
| `LangflowFlowsClient` | Langflowフロー管理 | `create`, `get`, `get_flow_by_id`, `update`, `delete` |

### 使用例 1: エージェント作成（Python）

```python
from ibm_watsonx_orchestrate.client.utils import instantiate_client
from ibm_watsonx_orchestrate.client.agents.agent_client import AgentClient

agent_client = instantiate_client(AgentClient)

payload = {
    "spec_version": "v1",
    "kind": "native",
    "name": "sample_native_agent",
    "description": "Sample agent created via Python client",
    "llm": "watsonx/meta-llama/llama-3-2-90b-vision-instruct",
    "style": "react",
    "instructions": "Answer user questions briefly."
}

result = agent_client.create(payload)
print(result.id, result.warning)
```

### 使用例 2: ツール登録（Pythonクライアント経由）

```python
from ibm_watsonx_orchestrate.client.utils import instantiate_client
from ibm_watsonx_orchestrate.client.tools.tool_client import ToolClient

tool_client = instantiate_client(ToolClient)

# 1) メタデータ作成（payloadはツール仕様に合わせる）
created = tool_client.create({
    "name": "my_tool",
    "description": "Example tool metadata"
})
tool_id = created["id"]

# 2) 実体(zip)アップロード
tool_client.upload_tools_artifact(tool_id, "/path/to/my_tool.zip")
```

### 使用例 3: ナレッジベース利用（Run経由検索）

`KnowledgeBaseClient` は CRUD/status が中心です。実運用では、KBを紐づけたエージェントに対して `RunClient` で問い合わせる形になります。

```python
from ibm_watsonx_orchestrate.client.utils import instantiate_client
from ibm_watsonx_orchestrate.client.agents.agent_client import AgentClient
from ibm_watsonx_orchestrate.client.chat.run_client import RunClient
from ibm_watsonx_orchestrate.client.threads.threads_client import ThreadsClient

agent_client = instantiate_client(AgentClient)
run_client = instantiate_client(RunClient)
threads_client = instantiate_client(ThreadsClient)

agent = agent_client.get_draft_by_name("ibm_agent")[0]
run = run_client.create_run(
    message="IBMの創業と主要な転換点を教えてください",
    agent_id=agent["id"],
    capture_logs=True
)

status = run_client.wait_for_run_completion(run["run_id"])
messages = threads_client.get_thread_messages(run["thread_id"])
print(status.get("status"))
print(messages)
```

### Run API の代表レスポンス例

```json
{
  "thread_id": "thread-123",
  "run_id": "run-456",
  "task_id": "task-789",
  "message_id": "msg-001"
}
```

```json
{
  "run_id": "run-456",
  "status": "completed",
  "thread_id": "thread-123",
  "task_id": "task-789",
  "message_id": "msg-001",
  "log_id": "log-abc"
}
```

---

## CLI コマンド

### グローバル構文

```bash
orchestrate [--version] [--debug] <command> [subcommand] [options]
```

- `--version`: ADK version と Developer Edition のイメージタグを表示
- `--debug`: 詳細トレースを有効化（`orchestrate --debug ...` の形で使用）

### トップレベルコマンド

`main.py` で公開されている主要グループは以下です。

| コマンド | 用途 |
|---|---|
| `env` | 環境の追加/有効化/一覧/削除 |
| `agents` | エージェント操作 |
| `tools` | ツール操作 |
| `toolkits` | MCPツールキット操作 |
| `knowledge-bases` | ナレッジベース操作 |
| `connections` | 接続設定操作 |
| `voice-configs` | 音声設定操作 |
| `server` | Developer Edition サーバ管理 |
| `chat` | Chat UI/CLI対話 |
| `models` | モデル/モデルポリシー |
| `channels` | チャネル設定 |
| `phone` | Phone設定 |
| `evaluations` | 評価実行 |
| `settings` | 設定管理 |
| `partners` | パートナー向けパッケージ生成 |
| `login` | 互換目的の非推奨コマンド |

### 主要コマンドのシンタックス

#### `env`

```bash
orchestrate env add -n <name> -u <url> [--activate] [--type ...] [--insecure|--verify <cert>]
orchestrate env activate <name> [--api-key ...] [--username ...] [--password ...]
orchestrate env list
orchestrate env remove -n <name>
```

#### `agents`

```bash
orchestrate agents import -f <agent.yaml|json|py> [--app-id <connection-app-id>]
orchestrate agents create --name <name> --description <desc> [--kind native|external|assistant] ...
orchestrate agents list [--kind ...] [--verbose]
orchestrate agents export -n <name> -k <kind> -o <output> [--agent-only]
orchestrate agents deploy -n <name>
orchestrate agents undeploy -n <name>
orchestrate agents remove -n <name> -k <kind>
```

#### `tools`

```bash
orchestrate tools import -k <openapi|python|flow|langflow> -f <file> [--app-id <id> ...] [-r <requirements.txt>] [-p <package-root>]
orchestrate tools list [--verbose]
orchestrate tools remove -n <name>
orchestrate tools export -n <name> -o <output.zip>
orchestrate tools auto-discover -e <env-file> -f <python-file> -o <output-file> [--llm <model>] [--function <name> ...]
```

#### `knowledge-bases`

```bash
orchestrate knowledge-bases import -f <kb.yaml|json|py> [--app-id <connection-app-id>]
orchestrate knowledge-bases list [--verbose]
orchestrate knowledge-bases status [--name <kb-name> | --id <kb-id>]
orchestrate knowledge-bases export -o <output.yaml> [--name <kb-name> | --id <kb-id>]
orchestrate knowledge-bases remove [--name <kb-name> | --id <kb-id>]
```

#### `connections`

```bash
orchestrate connections add --app-id <app-id>
orchestrate connections configure --app-id <app-id> --env <draft|live> --type <team|member> --kind <...>
orchestrate connections set-credentials --app-id <app-id> --env <draft|live> [credentials...]
orchestrate connections list [--env <draft|live>] [--verbose]
orchestrate connections export --app-id <app-id> -o <output>
orchestrate connections remove --app-id <app-id>
```

#### `channels`

```bash
orchestrate channels list
orchestrate channels import --agent-name <agent> --env <draft|live> -f <channel.yaml|json|py>
orchestrate channels list-channels --agent-name <agent> --env <draft|live> [--type <channel-type>]
orchestrate channels get --agent-name <agent> --env <draft|live> --type <channel-type> [--id <id>|--name <name>]
orchestrate channels create --agent-name <agent> --env <draft|live> --type <channel-type> --name <name> [--field key=value ...]
orchestrate channels export --agent-name <agent> --env <draft|live> --type <channel-type> [--id <id>|--name <name>] -o <output.yaml>
orchestrate channels delete --agent-name <agent> --env <draft|live> --type <channel-type> [--id <id>|--name <name>] [-y]
orchestrate channels webchat embed --agent-name <agent> --env <draft|live>
```

#### `phone`

```bash
orchestrate phone list
orchestrate phone import -f <phone.yaml|json|py>
orchestrate phone create --name <name> --type <genesys_audio_connector|sip_trunk> [--field key=value ...]
orchestrate phone list-configs [--type ...]
orchestrate phone get [--id <id>|--name <name>]
orchestrate phone attach [--id <id>|--name <name>] --agent-name <agent> --env <draft|live>
orchestrate phone detach [--id <id>|--name <name>] --agent-name <agent> --env <draft|live>
orchestrate phone add-number [--id <id>|--name <name>] --number <E.164> [--agent-name <agent>] [--env <draft|live>]
```

#### `server` / `chat`

```bash
orchestrate server start [-e <env-file>] [--with-doc-processing] [--with-voice] [--with-langflow] [--with-ai-builder]
orchestrate server stop [-e <env-file>] [--keep-vm]
orchestrate server reset [-e <env-file>] [--keep-vm]
orchestrate server logs [--id <container-id> | --name <container-name>] [-e <env-file>]

orchestrate chat start [-e <env-file>] [--skip-open]
orchestrate chat stop [-e <env-file>]
orchestrate chat ask --agent-name <agent> ["message"] [--include-reasoning]
```

### ローカル開発時の制約（実装仕様）

- `channels` と `phone` の authoring 操作はローカル環境でデフォルト拒否
- 例外的に hidden オプション `--enable-developer-mode` または `WXO_DEV_ONLY_ENABLE_LOCAL` で回避可能
- ただし `phone` の `sip_trunk` はローカルでハードブロック（Genesys Audio Connector のみ）

---

## 実践コマンド例（リポジトリ実例ベース）

### 1. `wxo-level-4` の IBM ナレッジエージェントを投入

```bash
orchestrate env activate local
orchestrate knowledge-bases import -f wxo-level-4/ibm_knowledge/knowledge_base/ibm_knowledge_base.yaml
orchestrate agents import -f wxo-level-4/ibm_knowledge/agents/ibm_agent.yaml
orchestrate agents deploy -n ibm_agent
orchestrate chat ask --agent-name ibm_agent "IBMの歴史を要約してください"
```

### 2. `wxo-level-4` の OpenAPI ツール + エージェント

```bash
orchestrate env activate local
orchestrate tools import -k openapi -f wxo-level-4/weatherman/tools/weather-api.yaml
orchestrate agents import -f wxo-level-4/weatherman/weatherman.yaml
orchestrate agents deploy -n weatherman
```

### 3. ADK のチャネル統合サンプル（Teams）

```bash
orchestrate agents import -f ibm-watsonx-orchestrate-adk/examples/channel-integrations/teams_channel/agents/channel_agent.yaml
orchestrate channels import \
  --agent-name channel_agent \
  --env draft \
  -f ibm-watsonx-orchestrate-adk/examples/channel-integrations/teams_channel/channels/teams_example.yaml
```

---

## 補足

- すべての詳細オプションは `orchestrate <command> --help` と `orchestrate <command> <subcommand> --help` で確認できます。
- 例外発生時の詳細トレースが必要な場合は `orchestrate --debug ...` を使用してください。


<!--
# API リファレンス

## Python クライアント

- `ibm_watsonx_orchestrate.client` パッケージの主要クラスとメソッドの概要。
- 使用例: エージェント作成、ツールインポート、ナレッジベース検索。

## CLI コマンド

- `orchestrate agents import -f <yaml>` など主要コマンドのシンタックスとオプション。
- 詳細は公式 CLI リファレンスを参照。

（必要に応じてエンドポイントやレスポンス例を追加）
-->
