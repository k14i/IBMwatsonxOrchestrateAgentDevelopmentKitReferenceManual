# トラブルシューティング

この章では、watsonx Orchestrate ADK の実装・サンプルに基づく代表的な問題と対処をまとめます。  
（根拠: `IBM/ibm-watsonx-orchestrate-adk`, `IBM/wxo-level-4`）

## まず最初に確認するコマンド

```bash
python --version
orchestrate --version
orchestrate --help
docker ps
```

サーバー起動後の確認:

```bash
orchestrate server logs
orchestrate server logs --name <container-name>
```

詳細スタックトレース付きで再実行:

```bash
orchestrate --debug server start -e .env
```

---

## 一般的な問題と対処法

| 症状 | 原因候補 | 対処 |
|------|----------|------|
| Docker が起動しない / `docker ps` が失敗 | Docker デーモン未起動、ホスト設定ミスマッチ | Docker エンジンを起動。必要に応じて `orchestrate settings docker host --orchestrate`（ADK管理）または `orchestrate settings docker host --user-managed` を設定 |
| Windows で Docker/WSL 系エラー | WSL 未導入・未初期化 | `wsl install --no-distribution` 実行後、再起動して再試行 |
| `orchestrate server start` で資格情報エラー | `.env` 必須項目不足 | `myibm` 系は `WO_ENTITLEMENT_KEY`、`orchestrate` 系は `WO_INSTANCE` と `WO_API_KEY` を確認 |
| `WO_DEVELOPER_EDITION_SKIP_LOGIN=true` で起動失敗 | 画像未取得のままログインをスキップ | 初回は skip を無効化して画像取得後に有効化 |
| サーバー起動がタイムアウト | 起動遅延、リソース不足、ヘルスチェック待ち不足 | `orchestrate server logs` で確認し、`.env` に `HEALTH_TIMEOUT=<秒>` を追加して再試行 |
| ドキュメント処理機能が無効 | `--with-doc-processing` なし、または必要設定不足 | `orchestrate server start -e .env --with-doc-processing` で起動。必要に応じて `WO_INSTANCE` / `WO_API_KEY` を設定 |
| メモリ不足で不安定 | VM リソース不足 | `orchestrate server edit --memory 24` などで増強して再起動 |
| ログが見えない | コマンド誤り | `orchestrate logs` ではなく `orchestrate server logs` を使用 |
| デバッグ有効化できない | `orchestrate settings --debug` は存在しない | グローバル `--debug` を使用（例: `orchestrate --debug agents import -f ...`） |
| エージェントがツール/KBを見つけられない | 依存 import 漏れ、名前不一致 | `orchestrate tools list -v` / `orchestrate knowledge-bases list -v` / `orchestrate agents list -v` で存在確認し再 import |
| KB import が失敗（拡張子エラー） | `-f` に PDF を直接指定 | `knowledge-bases import -f` は YAML/JSON/Python 定義ファイルを指定 |
| KB import が失敗（定義矛盾） | `documents` と `conversational_search_tool.index_config` の同時指定 | どちらか一方のみ指定 |
| 外部ベクトルストア利用時に失敗 | 接続情報不足 | Milvus / Elasticsearch 利用時は `--app-id` で接続を関連付ける |
| チャネル統合で認証失敗 | `.env` 名と YAML 参照の不一致 | Teams/Slack/Twilio/Genesys の必須キー名をサンプル YAML と合わせる |
| `channels import` がローカルで失敗 | ローカル authoring 制限 | 必要時のみ `--enable-developer-mode` を使用（開発専用・非推奨） |
| WebChat を通常チャネルとして作れない | WebChat の扱いが別 | `orchestrate channels webchat embed --agent-name <name> --env <draft|live>` を使用 |
| Genesys Audio Connector が動かない | `channels` 系コマンドを使っている | 音声電話は `orchestrate phone import` + `orchestrate phone attach` を使う |
| SIP 設定がローカルで失敗 | ローカルでは SIP 非対応 | ローカルは Genesys Audio Connector を使用 |

---

## ナレッジベース周りの実践確認

```bash
# 取り込み
orchestrate knowledge-bases import -f /path/to/knowledge_base.yaml

# 一覧
orchestrate knowledge-bases list

# 状態確認（インデックス構築完了待ち）
orchestrate knowledge-bases status -n <kb-name>
```

---

## チャネル/電話チャネルの実践確認

```bash
# チャネル種別
orchestrate channels list

# エージェントに紐づくチャネル一覧
orchestrate channels list-channels --agent-name <agent> --env draft

# 電話チャネル設定一覧
orchestrate phone list-configs

# 電話チャネル紐づけ一覧
orchestrate phone list-attachments --name <phone-config-name>
```

---

## 再現性の高い切り分け手順（推奨）

1. `orchestrate --debug server start -e .env` で起動し、最初のエラーを特定  
2. `orchestrate server logs` で関連コンテナログを確認  
3. `orchestrate tools list -v` / `orchestrate knowledge-bases list -v` / `orchestrate agents list -v` で依存不足を確認  
4. 問題のリソースだけ再 import（tools → knowledge-bases → agents の順）  
5. `orchestrate chat start` で最小対話テストを実施


<!--
# トラブルシューティング

## 一般的な問題と対処法

- **Docker が起動しない**: Docker Desktop または Colima が正しくインストールされているか確認し、`orchestrate settings` で Docker 設定を見直す。
- **エージェントのログが出力されない**: `orchestrate settings --debug` を有効にし、`orchestrate logs` コマンドでコンテナログを確認する。
- **ナレッジベースのインポート失敗**: ファイル形式（PDF/JSON）と文字エンコーディングを確認し、`orchestrate knowledge-bases import` のオプションを調整する。
- **チャネル統合で認証エラー**: `.env` の設定が正しいか、必要なスコープや API キーが有効か確認する。

（必要に応じて項目を追加）
-->
