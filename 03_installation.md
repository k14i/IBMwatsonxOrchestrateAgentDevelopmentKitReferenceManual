# インストール

このドキュメントでは、**watsonx Orchestrate ADK** のインストール手順を、以下の公式ソースに基づいて整理します。  
- [IBM/ibm-watsonx-orchestrate-adk](https://github.com/IBM/ibm-watsonx-orchestrate-adk)  
- [IBM/wxo-level-4](https://github.com/IBM/wxo-level-4)

## 前提条件
- **Python**: `3.11` 以上 `3.14` 未満（実質 `3.11 / 3.12 / 3.13`）。
- **マシンスペック（Developer Edition）**:  
  - 16GB RAM  
  - 8 cores  
  - 25GB disk  
  - `--with-doc-processing` を使う場合は **追加 3GB（合計 19GB RAM 以上）** を推奨。
- **Docker エンジン**: Docker Compose を実行できること。公式推奨は **Rancher Desktop** または **Colima**。
- **Git**: リポジトリ取得用。
- **ネットワーク**: Docker レジストリ/PyPI にアクセスできること。

## ADK パッケージのインストール
```bash
# 任意: ソース確認用にクローン
git clone https://github.com/IBM/ibm-watsonx-orchestrate-adk.git
cd ibm-watsonx-orchestrate-adk

# 仮想環境（推奨）
python -m venv .venv
source .venv/bin/activate          # macOS/Linux
.\.venv\Scripts\activate           # Windows

# インストール
python -m pip install --upgrade pip
python -m pip install --upgrade ibm-watsonx-orchestrate
```

## 推奨 Docker 設定
### Colima（macOS）
#### Intel Mac
```bash
colima start --cpu-type host --arch host --vm-type=vz --mount-type virtiofs -c 8 -m 16
```

#### Apple Silicon (M 系列)
```bash
colima start --cpu-type host --arch host --vm-type=vz --vz-rosetta --mount-type virtiofs -c 8 -m 16
```

### Rancher Desktop
- 設定は以下を参照:
  - `ibm-watsonx-orchestrate-adk/_docs/recommended-docker-settings/rancher-settings.md`
- Windows の場合は Rancher 設定前に WSL 導入が必要:
```bash
wsl install --no-distribution
```

## Docker ホストモード（ADK 設定）
ADK は Docker 実行先を切り替えできます。

```bash
# ADK 管理モード（既定）
orchestrate settings docker host --orchestrate

# 既存のローカル Docker を使うモード
orchestrate settings docker host --user-managed
```

- `--user-managed` は実装上「公式サポート外」警告が出る構成です。

## `.env` の準備（Developer Edition 起動前）
Developer Edition 起動時は、利用ソースに応じて資格情報が必要です。

### 1. `myibm`（既定）
- `WO_ENTITLEMENT_KEY` が必要。

### 2. `orchestrate`（`wxo-level-4/env` の例）
```env
WO_DEVELOPER_EDITION_SOURCE=orchestrate
WO_INSTANCE=<your instance URL>
WO_API_KEY=<your API key>
AUTHORIZATION_URL=https://iam.cloud.ibm.com/identity/token
USE_SAAS_ML_TOOLS_RUNTIME
# WO_DEVELOPER_EDITION_SKIP_LOGIN=true   # 初回イメージ取得後に必要なら有効化
```

## インストール後の確認
```bash
# CLI 確認
orchestrate --version
orchestrate --help

# Docker 確認
docker ps
```

Developer Edition を実際に起動して確認する場合:

```bash
orchestrate server start -e .env
orchestrate env activate local
orchestrate chat start
```

ログ確認:

```bash
orchestrate server logs
orchestrate server logs --name <container-name>
```

デバッグ（詳細スタックトレース）:

```bash
orchestrate --debug server start -e .env
```

## トラブルシューティング
| 症状 | 原因候補 | 解決策 |
|------|----------|--------|
| `orchestrate: command not found` | 仮想環境未有効化 / PATH 不一致 | `.venv` を有効化して再実行 |
| Python バージョンエラー | `3.11-3.13` 範囲外 | 対応 Python で再作成して再インストール |
| `WO_ENTITLEMENT_KEY is required...` | `myibm` ソースでキー未設定 | `.env` に `WO_ENTITLEMENT_KEY` を追加 |
| `WO_INSTANCE is required...` / `WO_API_KEY is required...` | `orchestrate` ソースの必須値不足 | `.env` に `WO_INSTANCE` と `WO_API_KEY` を設定 |
| 画像取得前に起動失敗（skip login） | `WO_DEVELOPER_EDITION_SKIP_LOGIN=true` を早期設定 | 初回は skip を外して実行し、取得後に有効化 |
| Windows で起動できない | WSL 未導入/未初期化 | `wsl install --no-distribution` 実行後、再起動 |
| 詳細エラーが見えない | `--debug` 未使用 | `orchestrate --debug <command>` で実行 |
| `orchestrate logs -f` が動かない | コマンド名違い | `orchestrate server logs` を使用 |

## 次のステップ
- **Developer Edition 詳細**: `wxo-docs/11_developer_edition.md`
- **Getting Started**: `wxo-docs/02_getting_started.md`
- **エージェント作成/デプロイ**: `wxo-docs/04_agent_builder.md`


<!--
# インストール

このドキュメントでは **watsonx Orchestrate ADK** のインストール手順と推奨 Docker 設定を詳しく説明します。OS ごとの注意点やトラブルシューティング情報も併せて記載しています。

## 前提条件
- **Python**: 3.11 以上 (3.13 推奨)。`python --version` でバージョンを確認してください。
- **Docker エンジン**: macOS (Colima または Rancher Desktop)、Windows (Docker Desktop)、Linux (Docker CE) がインストールされ、`docker ps` が正常に動作すること。
- **Git**: ソースコード取得のためにインストール済み。
- **ネットワーク**: 外部リポジトリへのアクセスが可能で、プロキシ環境の場合は Docker と pip のプロキシ設定が必要です。

## ADK パッケージのインストール
```bash
# 仮想環境の作成（推奨）
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
.\\venv\\Scripts\\activate   # Windows

# パッケージのインストール・アップグレード
pip install --upgrade pip
pip install --upgrade ibm-watsonx-orchestrate
```
インストールが完了すると `orchestrate --version` でバージョンが表示されます。

## 推奨 Docker 設定
### Colima（macOS）
#### Intel Mac
```bash
colima start \
  --cpu-type host \
  --arch host \
  --vm-type=vz \
  --mount-type=virtiofs \
  -c 8 -m 16
```
#### Apple Silicon (M 系列)
```bash
colima start \
  --cpu-type host \
  --arch host \
  --vm-type=vz \
  --vz-rosetta \
  --mount-type=virtiofs \
  -c 8 -m 16
```
### Rancher Desktop（macOS/Windows/Linux）
Rancher Desktop の設定は以下のドキュメントを参照してください。
- [_docs/recommended-docker-settings/rancher-settings.md](_docs/recommended-docker-settings/rancher-settings.md)

## OS 別追加設定
- **macOS**: `colima` または `rancher-desktop` が PATH に入っていることを確認。`brew install colima` でインストール可能。
- **Windows**: Docker Desktop の WSL 2 バックエンドを有効にし、`docker context ls` で `default` が選択されていることを確認。
- **Linux**: Docker CE のインストール後、`sudo usermod -aG docker $USER` でユーザーを docker グループに追加し、再ログイン。

## インストール後の確認
```bash
# CLI が正しくインストールされたか確認
orchestrate --help

# Docker コンテナが起動できるかテスト（軽量イメージ）
docker run --rm hello-world
```
上記コマンドがエラーなく完了すれば、インストールは成功です。

## トラブルシューティング
| 症状 | 原因候補 | 解決策 |
|------|----------|------|
| `orchestrate: command not found` | PATH にインストール先が含まれていない | 仮想環境を有効にするか、`~/.local/bin` を PATH に追加 |
| Docker デーモンが起動しない | Docker がインストールされていない、またはサービスが停止 | Docker Desktop / colima を起動し、`docker ps` が動作するか確認 |
| SSL エラー (pip) | プロキシ設定が不足 | 環境変数 `HTTPS_PROXY` と `HTTP_PROXY` を設定し、`pip config set global.trusted-host "pypi.org"` |
| `orchestrate` 実行時に `ModuleNotFoundError` | 依存パッケージが欠如 | `pip install -r requirements.txt`（ADK の `requirements.txt` が存在すれば） |

## 次のステップ
- **Developer Edition の起動**: `wxo-docs/11_developer_edition.md` を参照し、Docker Compose でローカル環境を立ち上げます。
- **Getting Started**: `wxo-docs/02_getting_started.md` でクイックスタート手順を実行してください。
-->
