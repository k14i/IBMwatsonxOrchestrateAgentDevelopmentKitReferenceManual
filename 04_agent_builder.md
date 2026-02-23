# エージェントビルダーガイド

このドキュメントでは、**watsonx Orchestrate ADK** の Agent Builder を使って、実運用可能なエージェントを作成する手順を説明します。  
内容は以下の2ソースに基づいています。  
- https://github.com/IBM/ibm-watsonx-orchestrate-adk  
- https://github.com/IBM/wxo-level-4

## Agent Builder の基本構成

ADK のエージェント（主に `kind: native`）は、次の構成で組み立てます。

- **エージェント定義（YAML）**: `spec_version`, `name`, `llm`, `style`, `instructions`, `tools`, `collaborators`, `knowledge_base` など
- **ツール**: Python (`@tool` デコレータ) または OpenAPI 仕様
- **ナレッジベース**: `knowledge-bases import` で取り込む YAML/JSON/Python 定義
- **任意の音声設定**: `voice-configs import` で読み込み、エージェントの `voice_configuration` で紐付け

## エージェント定義 YAML（実例ベース）

`wxo-level-4/city-agent/city_agent.yaml` や `wxo-level-4/weatherman/weatherman.yaml` と同じ形式です。

```yaml
spec_version: v1
kind: native
style: react
name: my_agent
llm: watsonx/meta-llama/llama-3-2-90b-vision-instruct
description: >
  サンプルエージェント
instructions: >
  ツール利用方針や回答ルールを記述
collaborators: []
tools:
  - forecast
knowledge_base: []
```

### 主要フィールド

- `spec_version`: 例では `v1`
- `kind`: 通常は `native`（省略時も native 扱い）
- `style`: `default`, `react`, `planner`, `custom` など
- `llm`: 文字列でモデル ID を指定（例: `groq/openai/gpt-oss-120b`, `watsonx/meta-llama/...`）
- `tools`: 事前に import 済みのツール名を列挙
- `collaborators`: 他エージェント名を列挙（自己参照は不可）
- `knowledge_base`: 事前に import 済みの KB 名を列挙（キー名は `knowledge_base`）

## ツール実装（Python）の正しい形式

ADK では `run()` 固定ではなく、`@tool` デコレータで公開します。  
（`ibm-watsonx-orchestrate-adk/examples/agent_builder/...` と `wxo-level-4/wxo-life-agent/tools/...` が実例）

```python
from ibm_watsonx_orchestrate.agent_builder.tools import tool

@tool(name="life_quote", description="年額保険料を計算")
def life_quote(amount: int, age: int):
    base_cost = amount * 0.001
    age_factor = (age / 1.5) * 0.1
    return base_cost + (base_cost * age_factor)
```

### ツール import

```bash
orchestrate tools import -k python -f /path/to/tool.py -r /path/to/requirements.txt
```

- `-r` はランタイム依存を同梱するために推奨
- ローカル import で必要なライブラリは、事前に `pip install -r ...` が必要なケースあり（`customer_care` 例）
- OpenAPI ツールは以下（`wxo-level-4/weatherman/tools/weather-api.yaml` が実例）

```bash
orchestrate tools import -k openapi -f /path/to/weather-api.yaml
```

## ナレッジベース作成（YAML import）

`knowledge-bases import` は PDF 直指定ではなく、**定義ファイル**を読み込みます。

```yaml
spec_version: v1
kind: knowledge_base
name: ibm_knowledge_base
description: General information about IBM and its history
documents:
  - path: IBM_wikipedia.pdf
    url: https://en.wikipedia.org/wiki/IBM
  - path: history_of_ibm.pdf
    url: https://en.wikipedia.org/wiki/History_of_IBM
```

```bash
orchestrate knowledge-bases import -f /path/to/ibm_knowledge_base.yaml
orchestrate knowledge-bases status -n ibm_knowledge_base
```

- `documents` は `path/url` 形式（ADK 例）と単純配列（`wxo-level-4` 例）の両方が使われています
- `ibm_knowledge` 例は PDF を扱うため `git lfs install` を先に実行

## 実践フロー（推奨）

1. Developer Edition 起動とローカル環境有効化
```bash
orchestrate server start -e .env
orchestrate env activate local
```

2. モデル確認（任意）
```bash
orchestrate models list
```

3. ツール import（Python/OpenAPI）
```bash
orchestrate tools import -k python -f /path/to/tool.py -r /path/to/requirements.txt
```

4. ナレッジベース import（必要な場合）
```bash
orchestrate knowledge-bases import -f /path/to/kb.yaml
```

5. 音声設定 import（必要な場合）
```bash
orchestrate voice-configs import -f /path/to/voice.yaml
```

6. エージェント import または create
```bash
orchestrate agents import -f /path/to/agent.yaml
# または
orchestrate agents create -f /path/to/agent.yaml
```

7. 動作確認
```bash
orchestrate chat start
# CLI から確認する場合
orchestrate chat ask --agent-name my_agent "テスト質問"
```

8. （必要時）デプロイ/アンドプロイ
```bash
orchestrate agents deploy -n my_agent
orchestrate agents undeploy -n my_agent
```

## 代表サンプル（2リポジトリ準拠）

- **customer_care**（ADK）  
  Python ツール + ServiceNow 連携 + collaborator エージェント  
  `examples/agent_builder/customer_care/import-all.sh`

- **customer_care_planner**（ADK）  
  `style: planner` + `custom_join_tool`（`format_task_results`）  
  `examples/agent_builder/customer_care_planner/agents/customer_care_agent.yaml`

- **ibm_knowledge**（ADK）  
  KB import 後に agent import。dynamic mode では `chat_with_docs.enabled: true` を使用  
  `examples/agent_builder/ibm_knowledge/import_all.sh`

- **voice_enabled_*（deepgram/elevenlabs/watson）**（ADK）  
  `voice-configs import` 後に agent import  
  `examples/agent_builder/voice_enabled_deepgram/import_all.sh` ほか

- **wxo-level-4 サンプル群**  
  `weatherman`（OpenAPI `forecast` ツール）  
  `life_insurance` / `monthly_payments` / `life_manager`（collaborators による委譲）  
  `internet_searcher`（`tavily:tavily-search`）

## デバッグと運用時チェック

- エージェント一覧: `orchestrate agents list -v`
- ツール一覧: `orchestrate tools list -v`
- KB 一覧: `orchestrate knowledge-bases list -v`
- サーバーログ: `orchestrate server logs` / `orchestrate server logs --name <container>`
- 詳細スタックトレース: `orchestrate --debug <command>`

## ベストプラクティス（ソース実装に沿った要点）

- Python ツールは `@tool` + 型ヒント + docstring を付与する
- YAML の `tools` には「ツール名」を書く（ファイルパスは書かない）
- `planner` スタイルでは `custom_join_tool` と `structured_output` を同時指定しない
- `collaborators` に自分自身を入れない
- 接続必須ツール（例: ServiceNow）は `connections` を先に構成してから import する
- サンプルは `import-all.sh` / `import_all.sh` を基準に再現する

## 参考リンク

- ADK ルート: https://github.com/IBM/ibm-watsonx-orchestrate-adk
- L4 サンプル: https://github.com/IBM/wxo-level-4
- API 詳細: `wxo-docs/09_api_reference.md`


<!--
# エージェントビルダーガイド

このドキュメントでは **watsonx Orchestrate ADK** のエージェントビルダー機能の概要と、実践的な作成手順を示します。エージェントは LLM とツール・ナレッジベースを組み合わせた実行単位で、YAML 定義と Python スクリプトで構成されます。

## エージェント作成の基本フロー
1. **エージェント定義ファイル (YAML) の作成**
   ```yaml
   name: my_agent
   description: サンプルエージェント
   llm:
     model: ibm/granite-13b
   tools:
     - name: weather_tool
       type: python
       entrypoint: tools/weather.py
   knowledge_bases:
     - name: faq_kb
   ```
   - `name` と `description` は任意の文字列。
   - `llm.model` には IBM が提供するモデル名を指定（例: `ibm/granite-13b`）。
   - `tools` で使用するツールを列挙し、`entrypoint` に実装スクリプトへのパスを記述。
   - `knowledge_bases` で参照するナレッジベース名を指定（事前にインポートが必要）。
2. **ツール実装 (Python)**
   `tools/weather.py` の例:
   ```python
   import requests
   
   def run(location: str) -> str:
       # ダミー天気情報取得ロジック
       return f"{location} の天気は晴れです。"
   ```
   - 関数名は `run` に固定。引数は任意の型ヒントを付与可能。
   - 必要に応じて外部ライブラリを `requirements.txt` に記載し、`orchestrate tools install` でインストール。
3. **ナレッジベースのインポート**
   ```bash
   orchestrate knowledge-bases import -f path/to/faq.pdf
   ```
   - インポート後、`orchestrate knowledge-bases list` で名前を確認し、YAML に記載。
4. **エージェントのデプロイ**
   ```bash
   orchestrate agents create -f my_agent.yaml
   orchestrate agents deploy -n my_agent
   ```
   - `create` で定義を登録、`deploy` で選択したチャネル（デフォルトは WebChat）にデプロイ。
5. **テストとデバッグ**
   - WebChat UI (`http://localhost:3000`) でエージェントに対話し、期待通りの応答が得られるか確認。
   - ログは `orchestrate logs -f wxo-agent-gateway` で取得。`DEBUG` モードは `.env` の `LOG_LEVEL=DEBUG` で有効化。

## ベストプラクティス
- **ツールはシンプルに**: 1 つの関数で完結させ、外部依存は最小限に抑える。
- **型ヒントと docstring**: LLM が自動的に引数を生成できるよう、型情報と説明を明示。
- **テストスクリプト**: `tests/` ディレクトリにユニットテストを配置し、`pytest` で検証。
- **バージョニング**: エージェント定義は Git 管理し、`version` フィールドでバージョンを付与。
- **エラーハンドリング**: ツール内部で例外を捕捉し、ユーザーに分かりやすいエラーメッセージを返す。

## サンプルエージェント
- **customer_care**: 医療保険向けカスタマーサポートエージェント。保険給付情報取得ツールと請求情報検索ツールを統合。
- **ibm_knowledge**: IBM に関するナレッジベース（PDF）をインポートし、質問応答エージェントを構築。
- **voice_enabled_example**: Deepgram、ElevenLabs、Watson の音声合成ツールを組み込んだエージェント。

## 参考リンク
- エージェント定義サンプル: `examples/agent_builder/customer_care/agent.yaml`
- ツール実装例: `examples/agent_builder/customer_care/tools/benefits.py`
- テスト実行例: `orchestrate agents test -n customer_care`
- 詳細 API リファレンスは `wxo-docs/12_api_reference.md` を参照。
-->
