# 開発者エディション

watsonx Orchestrate の Developer Edition（DE）は、ローカルで Orchestrate の主要コンポーネントを Docker 上に起動し、エージェント開発と検証を行うための実行環境です。  
この章は以下 2 ソースの内容に基づいています。

- [IBM/ibm-watsonx-orchestrate-adk](https://github.com/IBM/ibm-watsonx-orchestrate-adk)
- [IBM/wxo-level-4](https://github.com/IBM/wxo-level-4)

## 前提条件

- Python 3.11〜3.13
- Docker Engine（Colima / Rancher Desktop 推奨）
- Docker Compose が利用可能
- Git
- 推奨マシンスペック:
  - 8 vCPU
  - 16GB RAM
  - 25GB 以上の空きディスク
- `--with-doc-processing` を有効化する場合:
  - メモリ要件が増えます（CLI は 24GB を目安にメモリ確認/調整を行います）

## ディレクトリ構成（実体）

```text
src/ibm_watsonx_orchestrate/developer_edition/
├─ resources/
│  ├─ docker/
│  │  ├─ compose-lite.yml
│  │  ├─ default.env
│  │  ├─ proxy-config-single.yaml
│  │  ├─ start-up.sh
│  │  └─ db/migrations/...
│  ├─ lima/templates/docker.template.yaml
│  └─ wsl/cloud-init/ibm-watsonx-orchestrate.user-data
└─ vm_host/
   ├─ native.py
   ├─ lima.py
   ├─ wsl.py
   └─ vm_manager.py
```

## 起動方式（重要）

Developer Edition の起動は **CLI 経由が推奨**です。  
理由は、CLI が以下を自動処理するためです。

- `.env` のマージ
- イメージ取得用ログイン
- DB 起動順制御
- DB マイグレーション実行
- オプションプロファイル適用

`orchestrate server start` はバックエンド中心に起動し、`ui` は `--scale ui=0` で起動抑止されます。  
チャット UI は `orchestrate chat start` で別起動します。

## `.env` の準備

`default.env` をベースに、最低限の接続情報を設定します。  
`wxo-level-4/env` は `orchestrate` ソース向けの実例です。

```dotenv
WO_DEVELOPER_EDITION_SOURCE=orchestrate
WO_INSTANCE=<your instance URL>
WO_API_KEY=<your API key>
AUTHORIZATION_URL=https://iam.cloud.ibm.com/identity/token
```

補足:

- 画像取得を一度済ませた後にログインをスキップしたい場合は `WO_DEVELOPER_EDITION_SKIP_LOGIN=true`
- モデル接続情報は最低 1 系統必要です:
  - `WO_INSTANCE` 系
  - もしくは `WATSONX_APIKEY + WATSONX_SPACE_ID`
  - もしくは `GROQ_API_KEY`
  - もしくは Bedrock キー

## 起動手順（推奨: CLI）

1. サーバー起動
```bash
orchestrate server start -e .env --accept-terms-and-conditions
```

2. ローカル環境を有効化
```bash
orchestrate env activate local
```

3. エージェントを少なくとも 1 つ import/create  
`orchestrate chat start` はエージェントが 0 件だと失敗します。

4. チャット UI 起動
```bash
orchestrate chat start
```

5. アクセス先
- Chat UI: `http://localhost:3000/chat-lite`
- Connections UI（`--with-connections-ui` 指定時）: `http://localhost:3412/connectors`

## 主要オプション

| オプション | 目的 | 主な追加ポート |
|---|---|---|
| `--with-doc-processing` (`-d`) | ローカル Doc Processing 有効化 | 18081, 18082, 18083, 18084, 19080, 19443 |
| `--with-voice` (`-v`) | 音声コントローラ有効化 | 9876 |
| `--with-connections-ui` (`-c`) | Connections UI 有効化 | 3412 |
| `--with-langflow` | Langflow UI 有効化 | 7861 |
| `--with-ai-builder` | AI Builder 関連有効化 | 5321, 8081 |
| `--with-langfuse` (`-l`) | Langfuse observability | 3010, 3030 |
| `--with-ibm-telemetry` (`-i`) | IBM telemetry stack | 16686, 8765, 9200, 9202 |

注意:

- `--with-langfuse` と `--with-ibm-telemetry` は同時指定不可
- 企業プロキシ/CA 利用時は `--cert-bundle-path` を利用可能

## 運用コマンド

```bash
orchestrate server logs
orchestrate server logs --name wxo-server-db
orchestrate chat stop
orchestrate server stop
orchestrate server reset
orchestrate server edit --cpus 8 --memory 24
orchestrate server attach-docker
orchestrate server release-docker
orchestrate server purge
```

デバッグ時:

```bash
orchestrate --debug server start -e .env
```

## 手動 `docker compose`（上級者向け）

直接 `compose-lite.yml` を使う方法もありますが、通常は CLI 推奨です。

```bash
cd src/ibm_watsonx_orchestrate/developer_edition/resources/docker
cp default.env .env
docker compose -f compose-lite.yml up -d
```

プロファイル付き例:

```bash
docker compose -f compose-lite.yml --profile docproc --profile voice up -d
```

停止:

```bash
docker compose -f compose-lite.yml down
docker compose -f compose-lite.yml down -v
```

## よくある問題

- `chat start` が失敗する  
  - エージェント未作成が原因になりやすいです
- 起動がタイムアウトする  
  - `orchestrate server logs` で確認し、必要なら `.env` に `HEALTH_TIMEOUT` を追加
- `WO_DEVELOPER_EDITION_SKIP_LOGIN=true` で失敗  
  - 初回イメージ取得前は `false` で実行
- Connect Apps が UI で完了しない  
  - ローカル chat では `orchestrate connections set-credentials` を利用
- Doc Processing が重い/起動しない  
  - メモリ割当を増やす（`orchestrate server edit --memory 24` など）

## 参考リンク

- [ADK README](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/README.md)
- [compose-lite.yml](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/src/ibm_watsonx_orchestrate/developer_edition/resources/docker/compose-lite.yml)
- [default.env](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/src/ibm_watsonx_orchestrate/developer_edition/resources/docker/default.env)
- [Colima 推奨設定](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/_docs/recommended-docker-settings/coilma-settings.md)
- [Rancher 推奨設定](https://github.com/IBM/ibm-watsonx-orchestrate-adk/blob/main/_docs/recommended-docker-settings/rancher-settings.md)
- [wxo-level-4/env](https://github.com/IBM/wxo-level-4/blob/main/env)


<!--
# 開発者エディション

watsonx Orchestrate のローカル開発者エディションは、Docker コンテナ上でフルスタックの Orchestrate 環境を提供します。以下の手順でセットアップできます。

## 前提条件
- **Docker エンジン**がインストール済み（Colima または Rancher Desktop 推奨）。`docker ps` が正常に動作すること。
- **docker compose** が利用可能（Docker Desktop 付属、または `docker-compose` パッケージ）。
- **Git** と **Python 3.11+** がインストールされていること（開発ツールやスクリプト実行に必要）。

## ディレクトリ構成
```
src/ibm_watsonx_orchestrate/developer_edition/
├─ resources/
│  ├─ docker/
│  │  ├─ compose-lite.yml      # ライト版 Compose 定義（Redis, PostgreSQL, 各サービス）
│  │  ├─ default.env          # デフォルト環境変数（DB ユーザー/パスワード等）
│  │  ├─ proxy-config-single.yaml
│  │  └─ start-up.sh          # コンテナ起動スクリプト
│  └─ lima/…                 # Lima VM 用テンプレート（Mac M 系列向け）
└─ vm_host/…                 # VM 管理ユーティリティ（lima, wsl, native）
```

## 起動手順
1. **リポジトリのルートで** `cd src/ibm_watsonx_orchestrate/developer_edition/resources/docker`
2. 必要に応じて `default.env` をコピーし、ローカル環境に合わせて編集
   ```bash
   cp default.env .env
   # .env 内の POSTGRES_PASSWORD などを変更可能
   ```
3. Docker Compose を実行
   ```bash
   docker compose -f compose-lite.yml up -d
   ```
   これにより以下のサービスが起動します。
   - `wxo-server-db`（PostgreSQL）
   - `wxo-server-redis`
   - `wxo-server-connection-manager`
   - `ai-gateway`, `mcp-gateway`, `wxo-agent-gateway`
   - `ui`（WebChat UI）
4. 起動確認
   ```bash
   docker ps   # すべてのコンテナが "Up" と表示されること
   ```
5. ローカル UI にアクセス
   - WebChat: <http://localhost:3000>
   - 管理 UI: <http://localhost:3412>

## 環境変数の主な項目
| 変数 | 説明 |
|------|------|
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | データベース認証情報 |
| `WXO_SERVER_URL` | Orchestrate サーバーのベース URL |
| `AI_GATEWAY_REGISTRY` | AI Gateway イメージレジストリ |
| `MCP_GATEWAY_REGISTRY` | MCP Gateway イメージレジストリ |
| `UI_REGISTRY` | WebChat UI イメージレジストリ |
| `VOICE_ENABLED` | 音声機能の有効化 (`true`/`false`) |
| `LOG_LEVEL` | ログ出力レベル (`INFO`, `DEBUG` など) |
| `RESOURCE_LIMITS_CPU` | コンテナ CPU 上限（例: `2`） |
| `RESOURCE_LIMITS_MEMORY` | コンテナメモリ上限（例: `4g`） |

## デバッグ・トラブルシューティング
- **ログ確認**: `docker logs -f wxo-server-db` など、各コンテナ名でリアルタイムログを取得。
- **デバッグモード**: `.env` の `LOG_LEVEL=DEBUG` に設定し、`docker compose restart` で反映。
- **コンテナ再起動**: `docker compose -f compose-lite.yml restart`
- **クリーンアップ**: `docker compose -f compose-lite.yml down -v`（永続ボリュームも削除）
- **リソース制限**: `docker compose` の `deploy.resources.limits` を `compose-lite.yml` に追加可能。

## カスタマイズ例
- **CPU/メモリ増強**（Colima 使用時）:
  ```bash
  colima start --cpu 8 --memory 16
  ```
- **プロキシ設定**: `proxy-config-single.yaml` にプロキシ情報を記述し、`docker compose` 起動時にマウント。
- **追加サービス**: 必要に応じて `compose-lite.yml` にカスタムサービス（例: Elasticsearch）を追加し、`.env` で接続情報を設定。

## 参考リンク
- [_docs/recommended-docker-settings/coilma-settings.md](_docs/recommended-docker-settings/coilma-settings.md)
- [_docs/recommended-docker-settings/rancher-settings.md](_docs/recommended-docker-settings/rancher-settings.md)
- Official ADK Documentation: https://developer.watson-orchestrate.ibm.com/
-->
