# パラメータシート（PARAMETER.md）

## １．全体基本情報

| 項目 | 設定値 / パラメータ | 備考 |
| :--- | :--- | :--- |
| **AWS リージョン** | `ap-northeast-1` (Tokyo) | アジアパシフィック（東京） |
| **環境区分** | `Production`（個人利用） | - |
| **プロジェクト名** | `Wealth First Step` | プロジェクト識別子 |
| **システム名** | `支出管理用個人監視システム` | システム正式名称 |
| **リソースプレフィックス** | `wealth-first-step` | 各種AWSリソースの命名用 |

---

## ２．Amazon DynamoDB 設計

### 2.1 支出テーブル（`expenses`）
- **テーブル名**: `wealth-first-step-expenses`
- **キャパシティモード**: オンデマンド（On-Demand / PAY_PER_REQUEST）

| 属性名 | データ型 | キー種別 | 説明 / 設定例 |
| :--- | :--- | :--- | :--- |
| `user_id` | String | Partition Key | LINE ユーザーID（`12345...`） |
| `timestamp` | String | Sort Key | ISO8601形式（`2026-08-19T14:30:00Z`） |
| `category` | String | - | カテゴリ（`食費`,`日用品`,`娯楽` 等） |
| `amount` | Number | - | 金額（整数） |
| `memo` | String | - | 任意メモ |

### 2.2 予算テーブル (`budgets`)
- **テーブル名**: `wealth-first-step-budgets`
- **キャパシティモード**: オンデマンド（On-Demand）

| 属性名 | データ型 | キー種別 | 説明 / 設定例 |
| :--- | :--- | :--- | :--- |
| `user_id` | String | Partition Key | LINE ユーザーID（`12345...`） |
| `year_month` | String | Sort Key | 対象年月（`2026-08`） |
| `income` | Number | - | 月間収入 |
| `fixed_cost` | Number | - | 固定費合計 |
| `planned_investment` | Number | - | 投資予定額 |
| `other_cost` | Number | - | その他確定支出 |
| `surplus_budget` | Number | - | 計算済み余剰資金 ($収入 - 確定支出$) |

### 2.3 アラート状態管理テーブル（`alert_states`）
- **テーブル名**: `wealth-first-step-alert-states`
- **キャパシティモード**: オンデマンド（On-Demand）

| 属性名 | データ型 | キー種別 | 説明 / 設定例 |
| :--- | :--- | :--- | :--- |
| `user_id` | String | Partition Key | LINE ユーザーID（`12345...`） |
| `year_month` | String | Sort Key | 対象年月（`2026-08`） |
| `warning_sent` | Boolean | - | 🟡 70%警告送信フラグ (`true` / `false`) |
| `critical_sent` | Boolean | - | 🔴 90%危険送信フラグ (`true` / `false`) |

---

## ３．AWS Lambda 設計

### 3.1 基本設定
| 項目 | 設定値 | 備考 |
| :--- | :--- | :--- |
| **関数名** | `wealth-first-step-function` | - |
| **ランタイム** | Python 3.12 (または Node.js 20.x) | 開発言語に合わせて選択 |
| **アーキテクチャ** | `x86_64` (または `arm64`) | コスト重視なら (arm64) |
| **メモリ** | `128 MB` | 最小構成で十分稼働 |
| **タイムアウト** | `10 秒` | LINE応答要件 (3秒目安) を考慮 |
| **実行ロール** | `wealth-first-step-lambda-role` | 下記カスタムIAMポリシーをアタッチ |

### 3.2 構成環境変数 (Environment Variables)
※認証情報等の機密情報はコードへ直書きせず、すべて環境変数から取得します。

| 環境変数キー | 設定値 / 参照元 | 説明 |
| :--- | :--- | :--- |
| `LINE_CHANNEL_ACCESS_TOKEN` | `(LINE Messaging API Token)` | LINE Developersより発行 |
| `LINE_CHANNEL_SECRET` | `(LINE Channel Secret)` | Webhook 署名検証用 |
| `TABLE_EXPENSES` | `wealth-first-step-expenses` | DynamoDB 支出テーブル名 |
| `TABLE_BUDGETS` | `wealth-first-step-budgets` | DynamoDB 予算テーブル名 |
| `TABLE_ALERT_STATES` | `wealth-first-step-alert-states` | DynamoDB アラート状態テーブル名 |
| `WARNING_THRESHOLD` | `0.70` | 🟡 WARNING 判定閾値 (70%) |
| `CRITICAL_THRESHOLD` | `0.90` | 🔴 CRITICAL 判定閾値 (90%) |

---

## ４．Amazon API Gateway 設計

| 項目 | 設定値 | 備考 |
| :--- | :--- | :--- |
| **API タイプ** | HTTP API | 軽量・低コストなため選択 |
| **API 名** | `wealth-first-step-api` | - |
| **ルート (Route)** | `POST /webhook` | LINE Messaging API からの Webhook 受け口 |
| **統合** | Lambda 統合(`wealth-first-step-function`) | - |
| **ステージ** | `$default` (自動デプロイ有効) | - |

---

## ５．Amazon EventBridge Scheduler 設計（週次レポート）

| 項目 | 設定値 | 備考 |
| :--- | :--- | :--- |
| **スケジュール名** | `wealth-first-step-weekly-trigger` | - |
| **タイムゾーン** | `(UTC+09:00) Asia/Tokyo` | 日本標準時指定 |
| **スケジュールパターン** | Cron ベースのスケジュール | `0 20 ? * SUN *`（毎週日曜 20:00） |
| **フレックスタイム** | オフ | 遅延なく即時実行 |
| **ターゲット** | Lambda 関数 (`wealth-first-step-function`) | ターゲットAPI: AWS Lambda / Invoke |

---

## ６．Amazon CloudWatch Logs 設計

| 項目 | 設定値 | 備考 |
| :--- | :--- | :--- |
| **ロググループ名** | `/aws/lambda/wealth-first-step-function` | Lambda作成時に自動生成 |
| **ログ保持期間** | `14 日` | コスト削減のため無制限から変更 |

---

## ７．IAM ロール・ポリシー設計

### 7.1 IAM ロール名
`wealth-first-step-lambda-role`

### 7.2 許可ポリシー (Inline Policy 名: `wealth-first-step-policy`)
- **CloudWatch Logs**: `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`
- **DynamoDB**: `dynamodb:GetItem`, `dynamodb:PutItem`, `dynamodb:UpdateItem`, `dynamodb:Query` (対象3テーブルに限定)