# はじめに

## 前提条件

- **Python**: `3.11` 以上 `3.14` 未満（`3.11-3.13` サポート）
- **Docker エンジン**: Docker Compose が使えること（推奨: Colima または Rancher Desktop）
- **マシンスペック（Developer Edition）**: `16GB RAM / 8 cores / 25GB disk`
- **Document Processing を有効化する場合**: 追加メモリが必要（README では合計 `19GB` 以上を推奨）
- **Git**: サンプルを取得する場合に必要
- **本番接続する場合の資格情報**: `WO_INSTANCE` / `WO_API_KEY` など（利用形態に応じて）

確認コマンド:

```bash
python --version
docker ps
```

## 環境セットアップ手順

1. **ADK のインストール**

```bash
python -m venv .venv
source .venv/bin/activate           # macOS/Linux
# .venv\Scripts\activate            # Windows PowerShell

pip install --upgrade ibm-watsonx-orchestrate
```

2. **CLI の確認**

```bash
orchestrate --version
orchestrate --help
```

3. **Docker 推奨設定（macOS）**

- **Colima (Intel Mac)**

```bash
colima start --cpu-type host --arch host --vm-type=vz --mount-type virtiofs -c 8 -m 16
```

- **Colima (Apple Silicon / M 系列)**

```bash
colima start --cpu-type host --arch host --vm-type=vz --vz-rosetta --mount-type virtiofs -c 8 -m 16
```

- **Rancher Desktop**  
  ADK リポジトリの `_docs/recommended-docker-settings/rancher-settings.md` の設定に合わせてください。

4. **`.env` を準備（イメージ取得元に応じて）**

- **パターンA: MyIBM（デフォルト系）**
  - `WO_ENTITLEMENT_KEY` が必要

```bash
WO_ENTITLEMENT_KEY=<your_entitlement_key>
```

- **パターンB: Orchestrate インスタンス経由（`wxo-level-4/env` 例）**
  - `WO_DEVELOPER_EDITION_SOURCE=orchestrate`
  - `WO_INSTANCE`
  - `WO_API_KEY`
  - `AUTHORIZATION_URL=https://iam.cloud.ibm.com/identity/token`

```bash
WO_DEVELOPER_EDITION_SOURCE=orchestrate
WO_INSTANCE=<your_instance_url>
WO_API_KEY=<your_api_key>
AUTHORIZATION_URL=https://iam.cloud.ibm.com/identity/token
USE_SAAS_ML_TOOLS_RUNTIME=
```

5. **Developer Edition 起動**

```bash
orchestrate server start -e .env --accept-terms-and-conditions
```

6. **ローカル環境を有効化**

```bash
orchestrate env activate local
```

7. **Chat UI 起動（必要に応じて）**

```bash
orchestrate chat start
```

UI は通常 `http://localhost:3000/chat-lite` で利用します。

## クイックスタート手順

### 1. サンプル取得

```bash
git clone https://github.com/IBM/ibm-watsonx-orchestrate-adk.git
git clone https://github.com/IBM/wxo-level-4.git
```

### 2. ADK 公式サンプル（IBM Knowledge）を投入

```bash
cd ibm-watsonx-orchestrate-adk/examples/agent_builder/ibm_knowledge
./import_all.sh
```

このスクリプトは以下を実行します。
- `orchestrate env activate local`
- `orchestrate knowledge-bases import ...`
- `orchestrate agents import ...`

### 3. すぐに対話テスト（CLI）

```bash
orchestrate chat ask --agent-name ibm_agent "tell me about ibm history"
```

### 4. `wxo-level-4` の最小サンプル投入（任意）

```bash
orchestrate agents import -f wxo-level-4/city-agent/city_agent.yaml
orchestrate chat ask --agent-name city_agent "Tell me about Tokyo."
```

## 検証とデバッグ

- **バージョン確認**: `orchestrate --version`
- **全体ヘルプ**: `orchestrate --help`
- **モデル確認**: `orchestrate models list`
- **エージェント確認**: `orchestrate agents list`
- **Knowledge Base 確認**: `orchestrate knowledge-bases list`
- **サーバーログ（全体）**: `orchestrate server logs`
- **サーバーログ（特定コンテナ）**: `orchestrate server logs --name wxo-server`
- **詳細トレース有効化**: `orchestrate --debug <command>`

例:

```bash
orchestrate --debug server start -e .env
```

## 重要な注意点

- `orchestrate agents deploy` / `undeploy` は **Developer Edition（local）では実行不可** です。
- local 開発では `agents import` + `chat ask` / `chat start` で検証します。
- 停止と初期化:
  - 停止: `orchestrate server stop`
  - 完全リセット: `orchestrate server reset`

## 次のステップ

- `03_installation.md` でインストールと起動オプションを深掘り
- `04_agent_builder.md` でエージェント定義（`native/external/assistant`）を詳細化
- `05_channel_integrations.md` と `06_knowledge_bases.md` で実運用向け構成へ拡張


<!--
# はじめに

## 前提条件
- **Python**: 3.11 以上 (3.13 推奨)。`python --version` で確認してください。
- **Docker エンジン**: Colima (macOS) または Rancher Desktop がインストールされ、`docker ps` が正常に動作すること。
- **IBM watsonx Orchestrate アカウント**（本番環境で使用する場合）。
- **Git**: ソースコード取得のためにインストール済み。

## 環境セットアップ手順
1. **リポジトリのクローン**
   ```bash
   git clone https://github.com/IBM/ibm-watsonx-orchestrate-adk.git
   cd ibm-watsonx-orchestrate-adk
   ```
2. **Python 仮想環境の作成**（推奨）
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # macOS/Linux
   .\\venv\\Scripts\\activate   # Windows
   ```
3. **ADK パッケージのインストール**
   ```bash
   pip install --upgrade ibm-watsonx-orchestrate
   ```
4. **Docker 設定**
   - **Colima**（Intel Mac）:
     ```bash
     colima start --cpu-type host --arch host --vm-type=vz --mount-type virtiofs -c 8 -m 16
     ```
   - **Colima**（M 系列 Mac）:
     ```bash
     colima start --cpu-type host --arch host --vm-type=vz --vz-rosetta --mount-type virtiofs -c 8 -m 16
     ```
   - **Rancher Desktop**: 設定は [_docs/recommended-docker-settings/rancher-settings.md](_docs/recommended-docker-settings/rancher-settings.md) を参照。
5. **Developer Edition の起動**（詳細は `wxo-docs/11_developer_edition.md`）
   ```bash
   cd src/ibm_watsonx_orchestrate/developer_edition/resources/docker
   cp default.env .env   # 必要に応じて編集
   docker compose -f compose-lite.yml up -d
   ```
   起動後、`docker ps` で全コンテナが `Up` であることを確認。

## クイックスタート手順
1. **エージェント作成**
   ```bash
   orchestrate agents create -f examples/agent_builder/customer_care/agent.yaml
   ```
2. **エージェントデプロイ**（デフォルトは WebChat）
   ```bash
   orchestrate agents deploy -n customer_care
   ```
3. **テストチャット**
   - ブラウザで <http://localhost:3000> にアクセスし、エージェントと対話。
   - `orchestrate logs -f` でリアルタイムログを確認。

## 検証とデバッグ
- **CLI バージョン確認**: `orchestrate --version`
- **ヘルプ**: `orchestrate --help`
- **ログ取得**: `orchestrate logs -f <service-name>`（例: `orchestrate logs -f wxo-server-db`）
- **デバッグモード**: `orchestrate settings --debug` を有効にすると、詳細なスタックトレースが出力されます。

## 次のステップ
- 詳細な **Getting Started** ガイドは `wxo-docs/02_getting_started.md` に記載。
- エージェントビルダー、チャネル統合、ナレッジベースの作成方法はそれぞれのドキュメントをご参照ください。
-->
