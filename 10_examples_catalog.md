# サンプルカタログ

`ibm-watsonx-orchestrate-adk` と `wxo-level-4` に含まれるサンプルを、実ディレクトリ構成と README / スクリプト内容に基づいて整理します。

## 共通の実行パターン

1. 開発環境を起動（必要に応じて）  
2. 環境を有効化（多くのサンプルで `orchestrate env activate local`）  
3. サンプル配下の `import-all.sh` または `import_all.sh` を実行  
4. `orchestrate chat start` で動作確認

```bash
orchestrate env activate local
bash import-all.sh   # または import_all.sh
orchestrate chat start
```

---

## エージェントビルダー (`examples/agent_builder`)

| サンプル | パス | 概要 |
|---|---|---|
| customer_care | `examples/agent_builder/customer_care` | 医療系カスタマーケア。給付/請求/プロバイダ検索 + ServiceNow 連携ツールを読み込み、`customer_care_agent` と `service_now_agent` をインポート。 |
| customer_care_planner | `examples/agent_builder/customer_care_planner` | `style: planner` + `custom_join_tool` を使う構成。医療系ツールに加え `format_task_results.py` を利用。 |
| healthcare_provider | `examples/agent_builder/healthcare_provider` | OpenAPI ツール `get-healthcare-providers.yml` をインポートし、`healthcare_agent` から利用。 |
| ibm_knowledge | `examples/agent_builder/ibm_knowledge` | 2つの PDF (`IBM_wikipedia.pdf`, `history_of_ibm.pdf`) を使う KB サンプル。`classic mode` と `dynamic mode` の両方あり。 |
| voice_enabled_deepgram | `examples/agent_builder/voice_enabled_deepgram` | `voice-configs import` で Deepgram STT/TTS 設定を投入し、音声対応エージェントを作成。 |
| voice_enabled_elevenlabs | `examples/agent_builder/voice_enabled_elevenlabs` | Watson STT + ElevenLabs TTS の音声設定サンプル。 |
| voice_enabled_watson | `examples/agent_builder/voice_enabled_watson` | Watson STT/TTS の音声設定サンプル。 |

---

## チャネル統合 (`examples/channel-integrations`)

| サンプル | パス | 概要 |
|---|---|---|
| teams_channel | `examples/channel-integrations/teams_channel` | Teams チャネル設定。`TEAMS_APP_ID` などを `.env` で設定。 |
| slack_channel | `examples/channel-integrations/slack_channel` | Slack BYO 連携。`SLACK_CLIENT_ID` / `SLACK_BOT_TOKEN` などを使用。 |
| twilio_whatsapp_channel | `examples/channel-integrations/twilio_whatsapp_channel` | Twilio WhatsApp 連携。`TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN`。 |
| twilio_sms_channel | `examples/channel-integrations/twilio_sms_channel` | Twilio SMS 連携。Twilio 電話番号と webhook 設定が前提。 |
| facebook_messenger_channel | `examples/channel-integrations/facebook_messenger_channel` | Facebook Messenger 連携。App Secret / Verification Token / Page Access Token を使用。 |
| genesys_bot_connector_channel | `examples/channel-integrations/genesys_bot_connector_channel` | Genesys Bot Connector（テキスト）連携。Genesys OAuth 情報を使用。 |
| genesys_audio_connector_phone_channel | `examples/channel-integrations/genesys_audio_connector_phone_channel` | Genesys Audio Connector（電話）連携。`voice-configs`, `phone import`, `phone attach` まで実施。 |
| SIP_phone_channel | `examples/channel-integrations/SIP_phone_channel` | SIP 電話番号付与サンプル。`phone add-number` を使ってエージェントへ割り当て。 |

---

## フロービルダー (`examples/flow_builder`)

全 24 サンプル。多くが README に「Flow runtime を有効化して実行」と明記されています。

| 主題 | サンプル |
|---|---|
| 基本フロー | `hello_message_flow`, `hello_message_script_flow`, `hello_message_flow_datamap` |
| フォーム/ユーザー入力 | `user_activity`, `user_activity_no_files`, `user_activity_with_forms`, `book_a_flight` |
| 分岐・条件・計算 | `get_pet_facts`, `get_pet_facts_if_else`, `get_facts_numbers`, `get_insurance_rate` |
| スケジューリング/業務処理 | `schedule_helpdesk_alert`, `agent_scheduler`, `get_tuition_reimbursed`, `foreach_email` |
| 文書処理ノード | `text_extraction`, `document_classifier`, `document_extractor`, `document_extractor_structured`, `document_processing` |
| マルチエージェント連携 | `collaborator_agents`, `triage_workflow_agent_swarm` |
| ユースケース統合 | `extract_support_request`, `ibm_knowledge_to_emails` |

---

## Langflow (`examples/langflow`)

| サンプル | パス | 概要 |
|---|---|---|
| travel_advice | `examples/langflow/travel_advice` | `CityNews.json` を Langflow ツールとして読み込み。`city_news` 接続を作成し、Groq + Tavily を利用。 |
| travel_visa_enquiry | `examples/langflow/travel_visa_enquiry` | `IndexIndiaVisaInfo.json` / `QueryIndiaVisaInfo.json` を利用。`doc_search` 接続で Astra DB + watsonx.ai を利用。 |

備考: Langflow サンプルは `orchestrate server start -e .env --with-langflow` が前提です。

---

## 評価・テスト (`examples/evaluations`)

| サンプル | パス | 概要 |
|---|---|---|
| evaluate | `examples/evaluations/evaluate` | 基本評価データと `orchestrate evaluations evaluate` 実行例。 |
| evaluate_with_context_variable | `examples/evaluations/evaluate_with_context_variable` | `runtime_context` 付き評価。 |
| evaluate_with_file_upload | `examples/evaluations/evaluate_with_file_upload` | `file_upload` を含む評価シナリオ。 |
| generate | `examples/evaluations/generate` | `stories.csv` からテストケース生成。 |
| native_agent_validation | `examples/evaluations/native_agent_validation` | `validate-native` 用 TSV サンプル。 |
| external_agent_validation | `examples/evaluations/external_agent_validation` | `validate-external`（外部エージェント検証）用サンプル。 |
| red-teaming | `examples/evaluations/red-teaming` | `red-teaming list/plan/run` の実行例。 |
| analysis | `examples/evaluations/analysis` | `evaluations analyze` の単発/複数 run 解析例。 |
| cpd | `examples/evaluations/cpd` | CPD（IFM あり/なし）での評価手順と設定例。 |
| environment_manager | `examples/evaluations/environment_manager` | 評価前後の環境セットアップ/クリーンアップ自動化（README 記載あり）。 |
| quick-eval | `examples/evaluations/quick-eval` | `quick-eval` 用のデータセット例（README なし、データファイル中心）。 |

---

## 実験的サンプル (`examples/experimental`)

| サンプル | パス | 概要 |
|---|---|---|
| customer_care_style | `examples/experimental/agent_builder/customer_care_style` | `style: experimental_customer_care` と MCP ツールキット (`banking_mcp_server.yaml`) を使う技術デモ。チュートリアル文書と実装例が豊富。 |

---

## プラグイン (`examples/plugins`)

| 要素 | パス | 概要 |
|---|---|---|
| agent | `examples/plugins/agents/email_agent.yaml` | `agent_pre_invoke` に `guardrail_plugin`、`agent_post_invoke` に `email_masking_plugin` を設定。 |
| pre-invoke plugin | `examples/plugins/plugins/guardrail_plugin.py` | 入力テキストのブロック/マスキング。 |
| post-invoke plugin | `examples/plugins/plugins/email_masking_plugin.py` | 応答内メールアドレスのマスキング。 |
| tool | `examples/plugins/tools/python_tool_example.py` | `send_email_tool` の最小例。 |
| 一括投入 | `examples/plugins/import-all.sh` | 上記プラグイン/ツール/エージェントを順にインポート。 |

---

## `wxo-level-4` サンプル

`wxo-level-4` は L4 向けに整理された軽量サンプルセットです。

| サンプル | パス | 概要 |
|---|---|---|
| city agent | `wxo-level-4/city-agent/city_agent.yaml` | ツールなしで都市質問に回答する基本エージェント。 |
| internet searcher | `wxo-level-4/tavily-search-agent/internet_searcher.yaml` | `tavily:tavily-search` ツール利用前提の検索エージェント。 |
| ibm knowledge | `wxo-level-4/ibm_knowledge` | KB YAML + PDF + エージェント YAML の最小構成。 |
| weatherman | `wxo-level-4/weatherman` | OpenAPI ツール (`weather-api.yaml`) を使う天気エージェント。 |
| wxo life agent | `wxo-level-4/wxo-life-agent` | `life_insurance` と `monthly_payments` を `life_manager` が協調利用する構成。 |
| env template | `wxo-level-4/env` | SaaS 試用向けの環境変数テンプレート。 |

---

## 補足

- README がないサンプルも一部あります（例: `healthcare_provider`, `voice_enabled_*`, `quick-eval`）。その場合は `import-all` スクリプトと YAML/Python 定義が一次情報です。  
- 実行前に `orchestrate --help` / `orchestrate <group> --help` でコマンド差分を確認すると安全です。


<!--
# サンプルカタログ

以下は `ibm-watsonx-orchestrate-adk` に含まれる主要なサンプルの概要です。各サンプルは `examples/` ディレクトリ以下に配置されており、README や `readme.md` に詳細な手順が記載されています。

## エージェントビルダー (agent_builder)
- **customer_care**: 医療保険向けカスタマーケアエージェント。健康保険の給付情報取得や請求情報検索ツールを含む。
- **ibm_knowledge**: IBM に関するナレッジベース（PDF）をインポートし、質問応答エージェントを構築。
- **voice_enabled_***: 音声合成（Deepgram、ElevenLabs、Watson）を組み込んだエージェントのサンプル。

## チャネル統合 (channel-integrations)
- **teams_channel**: Microsoft Teams との統合手順とサンプルエージェント。
- **slack_channel**: Slack アプリ作成からエージェント接続までのフロー。
- **twilio_whatsapp_channel**: WhatsApp (Twilio) 連携サンプル。
- **genesys_bot_connector_channel** / **genesys_audio_connector_phone_channel**: Genesys 向けチャネル統合例。

## フロービルダー (flow_builder)
- **book_a_flight**: フライト予約フローのサンプル。
- **schedule_helpdesk_alert**: ヘルプデスクアラートスケジューラフロー。
- **user_activity** 系列: ユーザーアクティビティ収集フロー。
- **hello_message_flow** 系列: シンプルな挨拶フロー。

## Langflow サンプル (langflow)
- **travel_advice**: 旅行アドバイスエージェントを Langflow で構築。
- **travel_visa_enquiry**: ビザ問い合わせフローの例。

## 評価・テスト (evaluations)
- **cpd**: IBM Cloud Pak for Data 環境での評価サンプル。
- **native_agent_validation** / **external_agent_validation**: エージェントの検証フレームワーク。
- **red-teaming**: セキュリティ評価用サンプル。

## 実験的サンプル (experimental)
- **customer_care_style**: 高度なコンテキスト管理・ツールチェーンの実装例。
- **plugins**: カスタムプラグイン（メールマスキング、ガードレール等）のサンプル。

## プラグイン (plugins)
- **email_agent**: メール送信ツールを組み込んだエージェント。
- **guardrail_plugin**: 出力ガードレールの実装例。

各サンプルは `examples/<category>/<sample>/readme.md` に実行手順が記載されています。必要に応じて `import-all.sh` スクリプトで一括インポートできます。
-->
