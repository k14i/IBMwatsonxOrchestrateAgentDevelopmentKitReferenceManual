# アーキテクチャ図

この章では、`ibm-watsonx-orchestrate-adk` の `compose-lite.yml` と CLI 実装、および `wxo-level-4` の実行前提（`env`）に基づいて、Developer Edition の構成とデータフローを整理します。

## コアアーキテクチャ（Developer Edition）

```mermaid
flowchart LR
    subgraph Entry["Entry Layer"]
        U["User"]
        UI["WebChat UI (ui)<br/>http://localhost:3000/chat-lite"]
        CH["External Channels<br/>Teams / Slack / Twilio / Genesys"]
        AG["wxo-agent-gateway<br/>:8989"]
    end

    subgraph Core["Orchestration Core"]
        S["wxo-server<br/>:4321 (:4322 TLS)"]
        W["wxo-server-worker"]
        B["wxo-builder<br/>:4025"]
        T["wxo-tempus-runtime<br/>:9044"]
    end

    subgraph Integration["Integration & Runtime"]
        CM["wxo-server-connection-manager<br/>:3001"]
        AIG["ai-gateway<br/>:8787"]
        MCP["mcp-gateway<br/>:4444"]
        TRM["tools-runtime-manager<br/>:8080"]
        TR["tools-runtime<br/>:8000"]
        AR["agent-runtime<br/>:8001"]
    end

    subgraph Data["Data Layer"]
        PG["wxo-server-db (PostgreSQL)<br/>:5432"]
        R["wxo-server-redis<br/>:6379"]
        M["wxo-server-minio<br/>:9000/:9001"]
        V["wxo-milvus-standalone<br/>:19530"]
        E["wxo-milvus-etcd"]
    end

    U --> UI
    UI --> S
    CH --> AG
    AG --> S

    S <--> W
    B --> S
    B --> T

    S --> CM
    S --> AIG
    S --> MCP
    S --> TRM
    W --> TRM
    TRM --> TR
    TRM --> AR

    S --> PG
    S --> R
    W --> PG
    W --> R

    S --> M
    S --> V
    V --> E
```

## 主要コンポーネントの役割

| コンポーネント | 役割 |
|---|---|
| `wxo-server` / `wxo-server-worker` | エージェント実行、対話処理、非同期ワークロード処理 |
| `ai-gateway` | モデル推論ゲートウェイ（watsonx/Groq/Bedrock などの接続点） |
| `wxo-server-connection-manager` | OAuth/接続情報管理 |
| `mcp-gateway` | MCP ベースの接続・管理機能 |
| `tools-runtime-manager` / `tools-runtime` / `agent-runtime` | ツール実行管理とランタイム |
| `wxo-server-db` / `wxo-server-redis` | 永続データ、セッション/キュー |
| `wxo-server-minio` / `wxo-milvus-standalone` | オブジェクト保存とベクトル検索ストア |
| `ui` | ローカルチャット UI（`chat start` で起動） |
| `wxo-agent-gateway` | チャネル連携・コールバック経路 |

## 代表的フロー

1. **ローカルチャット**: User → `ui` → `wxo-server` →（必要に応じて）`ai-gateway` / `tools-runtime-manager` / `milvus`  
2. **チャネル連携**: External Channel → `wxo-agent-gateway` → `wxo-server`  
3. **ツール呼び出し**: `wxo-server` / `wxo-server-worker` → `tools-runtime-manager` → `tools-runtime` / `agent-runtime`  
4. **ナレッジ検索**: `wxo-server` / `wxo-server-worker` → `milvus`（ベクトル検索）+ `minio`（ドキュメント格納）

## オプション拡張（profiles）

```mermaid
flowchart TB
    S["wxo-server / wxo-server-worker"]
    UI["WebChat UI"]

    subgraph P["Optional Profiles (`orchestrate server start` flags)"]
        Voice["voice<br/>wxo-server-voice :9876"]
        ConnUI["connections-ui<br/>wxo-server-connections-ui :3412/connectors"]
        Langflow["langflow<br/>langflow :7861"]
        AIB["agent-builder<br/>wxo-agent-architect-server :5321<br/>cpe :8081"]
        Doc["docproc<br/>document-processing services<br/>18081/18082/18083/18084/19080/19443"]
        LF["langfuse<br/>langfuse-web :3010 + worker + clickhouse"]
        IT["ibm-telemetry<br/>jaeger + elasticsearch + frontend-server"]
    end

    UI --> Voice
    S --> AIB
    S --> Langflow
    S --> Doc
    S --> ConnUI
    S -. either/or .-> LF
    S -. either/or .-> IT
```

## 運用上のポイント

- `orchestrate server start` はバックエンド中心に起動し、`ui` は `--scale ui=0` で抑止されます。  
- UI は `orchestrate chat start` で別起動され、`http://localhost:3000/chat-lite` を使用します。  
- `wxo-level-4/env` は `WO_DEVELOPER_EDITION_SOURCE=orchestrate` を使う構成例です。

## 参照ソース

- [ibm-watsonx-orchestrate-adk/README.md](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/README.md)
- [ibm-watsonx-orchestrate-adk/src/ibm_watsonx_orchestrate/developer_edition/resources/docker/compose-lite.yml](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/src/ibm_watsonx_orchestrate/developer_edition/resources/docker/compose-lite.yml)
- [ibm-watsonx-orchestrate-adk/src/ibm_watsonx_orchestrate/cli/commands/server/server_command.py](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/src/ibm_watsonx_orchestrate/cli/commands/server/server_command.py)
- [ibm-watsonx-orchestrate-adk/src/ibm_watsonx_orchestrate/cli/commands/chat/chat_command.py](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/src/ibm_watsonx_orchestrate/cli/commands/chat/chat_command.py)
- [wxo-level-4/env](https://github.com/IBM/wxo-level-4/blob/main/env)


<!--
# アーキテクチャ図

以下は watsonx Orchestrate ADK の主要コンポーネント間のフローを示す Mermaid ダイアグラムです。

```mermaid
flowchart TD
    A[User] \-\->|Chat Request| B[wxo-agent-gateway]
    B \-\-> C[wxo-server]
    C \-\-> D[Connection Manager]
    D \-\-> E[Tools / Knowledge Bases]
    C \-\-> F[AI Gateway]
    C \-\-> G[MCP Gateway]
    B \-\-> H[WebChat UI]
    H \-\-> A
```
-->
