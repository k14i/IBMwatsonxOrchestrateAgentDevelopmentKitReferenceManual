# 概要

## watsonx Orchestrate とは

watsonx Orchestrate は、IBM のエージェント実行基盤です。  
`ibm-watsonx-orchestrate-adk` はその開発キット（ADK）で、Python ライブラリと CLI（`orchestrate`）として提供されます。開発者はエージェント・ツール・ナレッジベース・チャネル設定をローカルで反復開発し、完成後に本番インスタンスへ接続して展開できます。

ADK はローカル実行環境として **watsonx Orchestrate Developer Edition** を提供します。これは Docker Compose ベースの自己完結型スタックで、ノートPC/デスクトップ上で主要コンポーネントを起動して検証できる構成です。  
（main ブランチ上の ADK パッケージは `2.4.0`）

## 主な特徴

- **Python ライブラリ + CLI**  
  `orchestrate` CLI で `env`、`agents`、`tools`、`knowledge-bases`、`connections`、`channels`、`phone`、`voice-configs`、`server`、`chat` などを操作できます。
- **ローカル完結の Developer Edition**  
  `orchestrate server start` でローカル環境を起動し、`orchestrate chat start` で UI から対話確認できます。
- **宣言的なエージェント定義**  
  YAML/JSON/Python でエージェントを定義して `orchestrate agents import` で投入できます。`native`/`external`/`assistant` の種別があり、`react` などのスタイルを指定できます。
- **複数形式のツール取り込み**  
  `orchestrate tools import` は `python`、`openapi`、`flow`、`langflow` をサポートします。Python ツールは `@tool` デコレータで定義し、エージェントの `tools:` で参照します。
- **ナレッジベース（RAG）**  
  `orchestrate knowledge-bases import` でナレッジを投入できます。サンプルには PDF ベースの KB があり、動的モードや生成設定、信頼度しきい値、引用設定なども定義可能です。外部インデックス連携（Milvus / Elasticsearch / Custom Search / AstraDB）も型定義に含まれます。
- **マルチチャネル対応**  
  チャネル型として `webchat`、`twilio_whatsapp`、`twilio_sms`、`byo_slack`、`teams`、`facebook`、`genesys_bot_connector` が実装されています。
- **電話/音声拡張**  
  `phone` 設定は `genesys_audio_connector` と `sip_trunk` をサポートし、エージェントへのアタッチ/電話番号管理が可能です。`voice-configs` で STT/TTS（Watson / Deepgram / ElevenLabs / Emotech）を構成できます。
- **フロー実行・文書処理拡張**  
  `flow_builder` サンプルが豊富で、文書処理プロファイル有効化時はテキスト抽出や構造抽出フロー（PDF/DOCX/画像など）を実行できます。
- **接続管理（Connections）**  
  `connections` でアプリ接続を定義し、Team/Member 方式、Basic/Bearer/API Key/OAuth などの資格情報を管理してツールと連携できます。
- **観測・拡張プロファイル**  
  `server start` のオプションで `langfuse`、`ibm-telemetry`、`doc-processing`、`voice`、`langflow`、`connections-ui`、`ai-builder` を有効化できます。

## 主な概念

- **Environment**  
  CLI が操作対象とする実行先。`local`（Developer Edition）とリモート環境を切り替えて使います。
- **Agent**  
  LLM、指示、ツール、ナレッジベース、コラボレータ（他エージェント）を束ねる実行単位です。
- **Tool**  
  Python 関数、OpenAPI、Flow、Langflow から取り込む実行機能です。
- **Knowledge Base**  
  文書や外部インデックスを検索可能にした知識ストアです。
- **Connection**  
  外部 API や SaaS への認証情報を管理するオブジェクトです。
- **Channel**  
  Webchat/Slack/Teams/Twilio/Facebook/Genesys など、ユーザー接点の定義です。
- **Phone Config**  
  電話チャネル向けのグローバル設定（複数エージェントにアタッチ可能）です。
- **Voice Configuration**  
  STT/TTS、VAD、DTMF、アイドル時挙動など音声対話の詳細設定です。
- **Developer Edition**  
  `wxo-server` を中心に `ai-gateway`、`mcp-gateway`、`connection-manager`、`tools-runtime-manager`、`ui` などで構成されるローカル実行スタックです。

## 標準開発フロー

1. ADK をインストールする  
2. Developer Edition を起動する  
3. `local` 環境を有効化する  
4. ツール/ナレッジベース/エージェント/チャネルを順に import する  
5. Chat UI で動作確認する  
6. 必要に応じて本番環境を `env` で切り替えて展開する

```bash
pip install --upgrade ibm-watsonx-orchestrate

orchestrate server start -e .env
orchestrate env activate local

orchestrate tools import -k python -f tools/my_tool.py -r tools/requirements.txt
orchestrate knowledge-bases import -f knowledge_base/my_kb.yaml
orchestrate agents import -f agents/my_agent.yaml
orchestrate channels import --agent-name my_agent --env draft -f channels/my_channel.yaml

orchestrate chat start
```

## 典型的なユースケース

1. **社内ナレッジ QA**  
   `ibm_knowledge` サンプルのように PDF を KB 化し、履歴を踏まえた回答を返す。
2. **外部 API 連携アシスタント**  
   `healthcare_provider` や `weatherman` のように OpenAPI ツールを呼び出して回答。
3. **業務システム連携（ServiceNow）**  
   接続情報を `connections` で管理し、インシデント作成/参照をツール経由で実行。
4. **マルチエージェント分担**  
   `wxo-life-agent` の `life_manager` のように、保険見積りと月額計算を協調実行。
5. **マルチチャネル展開**  
   同一エージェントを Slack/Teams/Twilio/Facebook/Genesys/Webchat に配信。
6. **音声対応エージェント**  
   `voice_enabled_*` サンプルのように STT/TTS を設定して電話・音声チャネルに展開。

## 対象読者

- **アプリケーション開発者**  
  Python/CLI 中心でエージェントとツールを実装・検証したい人
- **ソリューションアーキテクト**  
  ローカル検証から本番接続までの構成・運用設計を行う人
- **AI エンジニア/データ担当**  
  プロンプト設計、KB 構成、評価ワークフローを設計する人

## アーキテクチャ概要

Developer Edition の中心は `wxo-server` で、ゲートウェイ群、接続管理、ツール実行基盤、UI、データストアを組み合わせて動作します。  
必要に応じて `voice`、`docproc`、`langflow`、`langfuse`、`ibm-telemetry` をプロファイルで追加します。

```mermaid
flowchart TD
    U["User"] --> C["Channels (Webchat/Slack/Teams/Twilio/Facebook/Genesys/Phone)"]
    U --> UI["UI (wxo-chat)"]
    C --> AG["wxo-agent-gateway"]
    UI --> AG
    AG --> S["wxo-server"]

    S --> CM["wxo-server-connection-manager"]
    S --> AIG["ai-gateway"]
    S --> MCP["mcp-gateway"]
    S --> TRM["tools-runtime-manager"]
    TRM --> TR["tools-runtime"]
    S --> AR["agent-runtime"]
    S --> TEMP["wxo-tempus-runtime"]

    S --> DB["PostgreSQL (wxo-server-db)"]
    S --> REDIS["Redis (wxo-server-redis)"]
    S --> OBJ["MinIO (object storage)"]
    S --> VEC["Milvus (vector store)"]
```

watsonx Orchestrate ADK は、上記の構成をローカルで再現しながら、エージェント開発を本番接続可能な形で進めるための実践的な開発キットです。


<!--
# 概要

## watsonx Orchestrate とは

watsonx Orchestrate は、IBM が提供する AI エージェント開発プラットフォームです。Large Language Model (LLM) と外部ツール、ナレッジベース、マルチチャネルを組み合わせ、業務フローの自動化や対話型アプリケーションの構築・デプロイをシームレスに実現します。ADK (Agent Development Kit) は、ローカル環境でのプロトタイピングから本番環境への移行を支援する開発者向けツールセットで、Docker コンテナ上にフルスタックの Orchestrate 環境を提供します。

## 主な特徴
- **マルチモーダルエージェント**: テキスト、音声、画像入力に対応し、自然言語処理だけでなく音声合成・認識も統合可能。
- **ツール統合**: 任意の Python スクリプトや外部 API をラップし、エージェントから直接呼び出せます（例: データベースクエリ、SaaS 連携、カスタムロジック）。
- **ナレッジベース検索**: PDF、CSV、JSON などのドキュメントをベクトル化し、高速検索が可能。RAG (Retrieval‑Augmented Generation) によるコンテキスト強化が容易です。
- **マルチチャネル対応**: WebChat、Microsoft Teams、Slack、WhatsApp (Twilio) など、エージェントを様々なユーザーインターフェースにデプロイできます。
- **Developer Edition**: Docker Compose で提供される全コンポーネント（Server、AI Gateway、MCP Gateway、Connection Manager、WebChat UI 等）をローカルで起動し、開発・テスト・デバッグが可能。
- **スケーラビリティ**: AI Gateway、MCP Gateway、Connection Manager が水平スケールをサポートし、エンタープライズ規模のトラフィックにも対応。
- **セキュリティとガバナンス**: IAM 統合、TLS 暗号化、ロールベースアクセス制御 (RBAC) を標準装備。

## 主な概念
- **エージェント**: LLM とツール・ナレッジベースを組み合わせた実行単位。YAML 定義で構成され、CLI/SDK からデプロイ可能。
- **ツール**: Python スクリプトや外部 API のラッパー。`toolkits` ディレクトリに配置し、エージェントから `tool_name.run()` で呼び出す。
- **ナレッジベース**: 文書・データベースをベクトル検索可能なリポジトリ。`orchestrate knowledge-bases import` コマンドでインポート。
- **チャネル**: エージェントをユーザーに提供するインターフェース。WebChat UI、Teams、Slack、WhatsApp など。
- **Developer Edition**: ローカル Docker 環境で提供される全コンポーネント（Server、Gateway、Connection Manager、UI 等）。

## 典型的なユースケース
1. **カスタマーサポート自動化**: FAQ データベースとツール連携で、顧客問い合わせに即時回答。
2. **社内ヘルプデスク**: 社内システム API と連携し、社員からの IT リクエストを自動処理。
3. **営業支援**: 製品情報や価格計算ツールを統合し、営業担当者がチャットで即座に見積もり作成。
4. **データ分析アシスタント**: データベースクエリツールと連携し、自然言語でデータ分析結果を取得。
5. **マルチチャネルマーケティング**: Teams、Slack、WhatsApp で同一エージェントを提供し、顧客接点を統合。

## 対象読者
- **開発者**: Python に慣れたエンジニアがエージェント、ツール、ナレッジベースを実装。
- **ソリューションアーキテクト**: システム全体の設計・統合、スケーラビリティ・セキュリティ要件の策定。
- **データサイエンティスト**: LLM のプロンプト設計、ナレッジベース作成、評価指標の設定。

## アーキテクチャ概要
以下の Mermaid ダイアグラムがシステム全体のコンポーネントとデータフローを示しています。詳細は `wxo-docs/12_architecture.md` を参照してください。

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

watsonx Orchestrate ADK は、上記のユーザーがローカル環境で迅速にプロトタイプを作成し、プロダクションへシームレスに移行できるよう設計されています。
-->
