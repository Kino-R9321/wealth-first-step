# 運用・障害記録 (OPERATION.md)

本ドキュメントは「支出管理用個人監視システム（Wealth First Step）」の運用記録、シナリオテスト結果、およびCloudWatch Logs 等で検知した障害・エラー対応履歴を管理するログファイル

---

## Phase 1　ドキュメント定義と作成

### 要件定義と各種ドキュメントの作成（8/21完了）

## Phase 2　各リソース（AWS/LINE）のインフラ基盤構築

- **実施内容**:
  - 新規 LINE 公式アカウントおよび Messaging API チャネル (`Wealth-First-Step`) を作成し、 `LINE_CHANNEL_ACCESS_TOKEN` と `LINE_CHANNEL_SECRET` を発行。
  - DynamoDB に 3テーブル (`wealth-first-step-expenses`, `wealth-first-step-budgets`, `wealth-first-step-alert-states`) をオンデマンド設定 (キー構成: `user_id`, `timestump`/`year_month` (S)) で作成。
  - Lambda 関数 `wealth-first-step-function` (Python 3.12) を作成し、環境変数を設定。
  - API Gateway (HTTP API) トリガーを追加し、LINE の Webhook URL 設定にて疎通確認 (検証成功)。
- **結果**: 正常完了。phase2 のインフラ基盤構築がすべて完了。

- **実施内容**:
  - LINE 公式アカウントの応答設定変更（自動応答チャットOFF、WebhookをON）
  - Lambda 関数にテスト用Python（3.12）コードをデプロイし、LINE トーク画面からのメッセージをオウム返しで返信処理できるかを検証。
- **結果**: 正常に返答。LINE × API Gateway × Lambda の双方向通信基盤が完成。

* 8/21完了

---

## Phase 3  ロジック実装

- **実施内容**:
  - IAMロールに DyanmoDB アクセス権限を追加
  - 本番用 Lambda コード（`lambda_function.py`）をデプロイしLINEからのテキスト解析処理を構築。
  - 予算設定（`wealth-first-step-budgets`）, 支出登録（`wealth-first-step-expenses`）, 集計計算, 閾値アラート（70%90%）の動作検証を実施。
- **結果**:
  - 予算設定・支出登録・集計確認の双方向通信およびデータ保存を正常に確認。
  - 予算超過アラート（70%注意・90%警告）および入力バリデーションの正常動作を確認。

* 8/24完了

---

## Phase 4  週次レポートの実装 / LINEリッチメニュー設定

- **実施内容**:
  - Amazon EventBridge Scheduler にて週次通知用のスケジュールを作成
  - 専用のLINEアカウントにてトークルーム内のリッチメニュー作成
- **結果**:
  - 毎週日曜20:00に自動で週次レポートの配信実行トリガーの構築・有効化完了。
  - 「今月」「ヘルプ」のみのシンプル構成で作成。予算設定などは直接入力で実行。確認。正常動作確認完了。

* 8/25完了

