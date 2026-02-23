# ナレッジベース

watsonx Orchestrate ADK では、ナレッジベースは **YAML / JSON / Python の定義ファイル**として作成し、`orchestrate knowledge-bases import` で取り込みます。  
この章は以下のソースにある実装・サンプルに基づいています。

- `ibm-watsonx-orchestrate-adk/examples/agent_builder/ibm_knowledge/*`
- `wxo-level-4/ibm_knowledge/*`
- `ibm-watsonx-orchestrate-adk/src/ibm_watsonx_orchestrate/cli/commands/knowledge_bases/*`

## サンプルナレッジベース

- **IBM knowledge（classic mode）**  
  `ibm-watsonx-orchestrate-adk/examples/agent_builder/ibm_knowledge/knowledge_base/ibm_knowledge_base.yaml`  
  2つの PDF（`IBM_wikipedia.pdf`, `history_of_ibm.pdf`）を `documents` として登録する基本例です。

- **IBM knowledge（dynamic mode）**  
  `ibm-watsonx-orchestrate-adk/examples/agent_builder/ibm_knowledge/knowledge_base/ibm_knowledge_base_dynamic_mode.yaml`  
  KB + ツール（`get_stock_price`）を併用する例です。対応エージェント側で `chat_with_docs.enabled: true` を設定しています。

- **L4 版 IBM knowledge**  
  `wxo-level-4/ibm_knowledge/knowledge_base/ibm_knowledge_base.yaml`  
  `conversational_search_tool` の `generation` / `confidence_thresholds` / `query_rewrite` / `citations` を使った設定例です。

- **注意（誤解しやすい点）**  
  `examples/agent_builder/customer_care/tools/...` はナレッジベースではなく **Python ツール**です。

## 定義ファイルの基本形

### 1. ドキュメント取り込み型（built-in index）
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

- `documents` は `["file1.pdf", "file2.pdf"]` 形式でも、`path/url` オブジェクト形式でも利用可能です。
- `path` が相対パスの場合、**KB定義ファイルのディレクトリ基準**で解決されます。

### 2. conversational_search_tool を使う設定（L4 例）
```yaml
spec_version: v1
kind: knowledge_base
name: ibm_knowledge_base
description: General information about IBM and its history
documents:
  - IBM_wikipedia.pdf
  - history_of_ibm.pdf
conversational_search_tool:
  generation:
    prompt_instruction: Custom instruction
    generated_response_length: Moderate
  confidence_thresholds:
    retrieval_confidence_threshold: Low
    response_confidence_threshold: Low
  query_rewrite:
    enabled: true
  citations:
    citations_shown: -1
```

## 作成手順（実運用フロー）

1. **Developer Edition 起動・環境有効化**
```bash
orchestrate server start -e .env
orchestrate env activate local
```

2. **（サンプルPDFを使う場合）Git LFS を有効化**
```bash
git lfs install
```

3. **KB 定義ファイルを import**
```bash
orchestrate knowledge-bases import -f /path/to/knowledge_base.yaml
```

4. **状態確認**
```bash
orchestrate knowledge-bases list
orchestrate knowledge-bases status -n ibm_knowledge_base
```

5. **エージェント側で参照**
```yaml
knowledge_base:
  - ibm_knowledge_base
```

6. **エージェント import**
```bash
orchestrate agents import -f /path/to/agent.yaml
```

## 重要な仕様（CLI 実装準拠）

- `knowledge-bases import` の `-f` は **YAML/JSON/Python** 用です。  
  PDF ファイルを直接 `-f` に渡す方式ではありません。
- 同名 KB が既に存在する場合、`import` は **更新（update）** として扱われます。
- `documents` を使う KB は import 時に内部ステータスをポーリングします。必要に応じて `status` で追跡できます。
- `documents` と `conversational_search_tool.index_config` は同時指定できません（どちらか一方）。
- 外部インデックス（Milvus / Elasticsearch）利用時は接続情報が必要で、`--app-id` により接続を関連付けます。

## 更新・削除・エクスポート

```bash
# 削除
orchestrate knowledge-bases remove -n ibm_knowledge_base

# エクスポート（yaml）
orchestrate knowledge-bases export -n ibm_knowledge_base -o ./ibm_knowledge_base.yaml

# エクスポート（zip）
orchestrate knowledge-bases export -n ibm_knowledge_base -o ./ibm_knowledge_base.zip
```

## トラブルシューティング

| 症状 | 原因候補 | 解決策 |
|------|----------|--------|
| `file must end in .json, .yaml, .yml or .py` | PDF を直接 `-f` に指定している | KB 定義ファイル（YAML/JSON/Python）を作成して import |
| `Must provide either "documents" or "conversational_search_tool.index_config", but not both` | 定義が排他的条件に違反 | どちらか一方のみ指定 |
| `Must provide exactly one conversational_search_tool.index_config` | 外部インデックス設定数が不正 | `index_config` を1件にする |
| `No connection exists with the app-id` | `--app-id` で指定した接続が未作成 | 先に connection を作成して再実行 |
| 取り込み完了が不明 | インデックス構築中 | `orchestrate knowledge-bases status -n <name>` で確認 |

## ベストプラクティス

- KB とツールを分離して設計する（`customer_care/tools` はツール例）。
- エージェント YAML の参照キーは `knowledge_bases` ではなく **`knowledge_base`** を使う。
- 同名 import で更新できるため、毎回 `remove` は必須ではありません。
- PDF サンプル利用時は LFS を有効化し、実ファイルが取得できていることを確認する。


<!--
# ナレッジベース

Watsonx Orchestrate では、エージェントが参照できるナレッジベースを簡単に作成・インポートできます。以下は ADK に同梱されているサンプルと、一般的な作成手順です。

## サンプルナレッジベース

- **IBM 歴史** (`wxo-level-4/ibm_knowledge/knowledge_base/ibm_knowledge_base.yaml`)
  - PDF 資料 `history_of_ibm.pdf` と `IBM_wikipedia.pdf` をインポートし、検索可能なベクトルストアを構築します。
- **医療情報** (`examples/agent_builder/customer_care/tools/...`)
  - 医療保険や請求情報を取得する Python スクリプトがサンプルとして提供されています。

## 作成手順

1. **データ準備**: PDF、テキスト、CSV、JSON などのファイルを用意します。
2. **インポートコマンド**:
   ```bash
   orchestrate knowledge-bases import -f path/to/your/file.pdf
   ```
   複数ファイルはディレクトリ指定で一括インポート可能です。
3. **インデックス確認**:
   ```bash
   orchestrate knowledge-bases list
   ```
   登録されたナレッジベースが表示されます。
4. **エージェントで利用**: エージェント定義の `knowledge_bases` フィールドに登録名を記述します。

## ベストプラクティス
- テキスト抽出が必要な PDF は文字コードが UTF‑8 であることを確認。
- 大量データは分割してインポートし、インデックスサイズを管理。
- 更新時は `remove` → `import` のサイクルで最新状態を保ちます。

詳細は公式ドキュメントの **ナレッジベース** セクションをご参照ください。
-->
