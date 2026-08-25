# 支出管理用個人監視システム（Wealth First Step）

![License](https://img.shields.io/badge/AWS-Serverless-orange)
![License](https://img.shields.io/badge/LINE-Messaging%20API-green)
![License](https://img.shields.io/badge/Status-Active-blue)

## 📌 プロジェクト概要
**Wealth First Step**は、単なる「支出後の履歴記録」にとどまらず、**「リアルタイムに支出状況を継続監視し、使いすぎを未然に防ぐための外部シグナル（アラート）を提供する意思決定支援システム」** です。

日常のメイン導線である LINE(トーク画面・リッチメニュー) から手軽に支出を登録し、あらかじめ設定した「当月の余剰資金」に対する消化率（%）を算出。閾値を超えた場合に自動で警戒通知を発報します。

---

## 💡 背景と目的
従来の家計簿アプリは、「使った後に振り返る」ものが多く、購入時点での意思決定に介入しづらい課題がありました。
本システムは以下の思想のもと構築されています。

1. **行動変容の支援**: 支出禁止や強制制限は行わず、警告（シグナル）を提示して自発的な判断を促す
2.  **ストレスのない入力**: LINE トーク画面から「カテゴリ 金額  メモ」に加え、画面下の2分割リッチメニュー（「今月」「ヘルプ」）でワンタップ操作を実現
3.  **ノイズの低減（再発報制御）**: アラートは初回到達時の月1回のみに抑え、通知の慣れ（無視）を防止
4.  **運用・監視を考慮したアーキテクチャ**: 監視オペレーターから設計・構築・運用エンジニアへのステップアップを見据え、AWS CloudWatch を用いたログ監視・エラー追跡フローを組み込み

---

## 🏗️ システム構成 (Architecture)

```mermaid
flowchart TD
    User(("ユーザー"))
    LINE["LINE Messaging API"]
    ApiGateway["API Gateway"]
    Lambda["AWS Lambda"]
    DynamoDB[("DynamoDB")]
    CloudWatch["CloudWatch"]
    Scheduler["EventBridge Scheduler"]

    User <-->|"LINEメッセージ送受信"| Line
    Line -->|"Webhook / HTTPS"| ApiGateway
    ApiGateway -->|"Trigger"| Lambda
    Lambda <-->|"Read / Write"| DynamoDB
    Lambda -->|"Log"| CloudWatch
    Scheduler -->|"週次レポート定期実行(毎週日曜20:00)"| Lambda
```

---

## 🔨 仕様技術・スタック（Tech Stack）

- **インフラ / サーバーレス**: AWS (Lambda, API Gateway, DynamoDB, EventBridge Scheduler, CloudWatch Logs, IAM)
- **外部 API**: LINE Messaging API (Webhook 連携, 2分割リッチメニュー)
- **開発・コード管理**: Python 3.12, Git, GitHub
- **ドキュメント管理**: Markdown ( DESIGN.md / PARAMETER.md / OPERATION_LOG.md )

---

## 🚨 アラート・通知仕様

| レベル | 発報条件 | 通知のタイミング | 内容 |
| :--- | :--- | :--- | :--- |
| 🔵 **weekly Report** | 毎週日曜 20:00 (JST) | 定期実行 (EventBridge) | 今週の支出・当月累計・残額サマリー |
| 🟡 **WARNING** | 当月支出割合 > **70%** | **初回到達時の月1回のみ** | 70%超過警告、現在の残額提示 |
| 🔴 **CRITICAL** | 当月支出割合 > **90%** | **初回到達時の月1回のみ** | 90%超過警告、最終確認の促し |

※月が変わるとアラート状態(発報フラグ)は自動リセットされます。

---

## 🧾 成果物・ドキュメント一覧

リポジトリ内には本システムの設計・運用に関わる以下の資料を格納しています。

* [基本設計書 (`DESIGN.md`)](./DESIGN.md): 要件定義、シーケンス、データモデル、状態制御ロジック
* [パラメータシート (`PARAMETER.md`)](./PARAMETER.md): AWS 各リソース設定値、環境変数、IAM ポリシー
* [運用・障害記録 (`OPERATION_LOG.md`)](./OPERATION_LOG.md): 実運用におけるテスト結果、ログ監視記録、修正履歴

---

## 🚀 運用・監視記録 (Operations)

CloudWatch Logs を活用し、ログレベル(`INFO` / `WARN` / `ERROR`)に応じたログ出力を行っています。
万が一のシステムエラーや LINE 連携失敗時は、CloudWatch Logs からエラー要因を特定し、GitHub Issue 経由で修正・リリースを実施する運用フローを構築しています。

