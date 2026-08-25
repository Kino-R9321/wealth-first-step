# 基本設計書（DESIGN.md）

## プロジェクト情報
* **プロジェクト名：** Wealth First Step
* **システム名：** 支出管理用個人監視システム

---


## １．システム概要
### 1.1 背景・目的
従来の家計簿アプリや支出監理システムは、「支出した後の履歴管理」に焦点をあてたものが多く、リアルタイムな無駄遣いの防止にはつながりにくい課題があった。
本システムは、支出後管理ではなく、　**「現在の支出状況を継続的に監視し、使い過ぎに気づくための外部シグナル（アラート）」**　を提供することを目的とする。

なお、本システムは購入の禁止や制限は行わず、シグナルを基にした最終的な支出の意思決定は利用者本人が行う、**「意思決定支援システム」** として位置付ける。

### 1.2 システムの特徴
- **日常導線への組み込み**：LINE Messaging API を利用し、日常的なメッセージ入力で手軽に支出登録・状況確認が可能。
-  **動的な余剰資金監視**：収入と確定支出（固定費・積立投資・返済等）から算出した「当月の余剰資金」を基準とし、消化率（％）に応じて警告を発報。
- **スパム防止（再発報制御）**：同一月内において、各アラートレベル（WARNING / CRITICAL）の発報は最大1回に制限。
- **運用・監視を考慮した設計**：AWS Lambda および CloudWatch Logs を用いたサーバーレス構成とし、ログ監視やエラーハンドリングを考慮。

---

## ２．要件定義

### 2.1 機能要件
| ID | 要件名 | 詳細説明 |
| :--- | :--- | :--- |
| **FR-01** | LINE支出登録 | ユーザーがLINEトークン画面から支出内容（カテゴリ、金額、任意メモ）を入力・登録できること |
| **FR-02** | 支出データ保存 | 登録された支出データを Dynamo DB(`expenses` テーブル)へ保存できること |
| **FR-03** | 支出集計 | 当月の支出合計額を自動的に算出できること |
| **FR-04** | 支出割合算出 | 設定された余剰資金に対する当月支出累計の割合（支出消化率 %）を算出できること |
| **FR-05** | 週次レポート通知 | 毎週1回、定期実行（EventBridge）により当月の支出状況サマリーをLINEへ自動通知すること |
| **FR-06** | WARNINGアラート発報 | 支出消化率が **70%** を超過した場合、🟡 WARNING アラートを発報すること |
| **FR-07** | CRITICALアラート発報 | 支出消化率が **90%** を超過した場合、🔴 CRITICAL アラートを発報すること |
| **FR-08** | 再発報制御 | 同一月内において、🟡WARNING / 🔴CRITICAL の発報はそれぞれ**初回到達時の1回のみ**とすること |
| **FR-09** | 月次リセット | 月が変わった際、アラート発報状態および集計対象月を自動てきにリセット・切り替えること |
| **FR-10** | 状態問い合わせ | ユーザーがLINEから「現在の状況」「今月の残高」「今週の支出」などを即時に問い合わせ・取得できること |
| **FR-11** | リッチメニュー導線 | LINE画面下に「今月」や「ヘルプ」の2分割リッチメニューを配置し、ワンタップでコマンド実行できること |

### 2.2 非機能要件
- **コスト**: AWS無料枠およびLINE Messaging API フリ－プランの範囲内で運用する。
- **可用性**: 個人利用を前提とし、厳格なSLA（24時間365日の高可用性）は求めないが、Lambdaの自動スケールにより必要十分な応答性を確保する。
- **セキュリティ**:
   - IAM による最小権限の原則に基づくアクセスコントロール。
   - API Gateway 経由でのみデータベースアクセスを許可。
   - LINE チャネルアクセストークン等の認証情報は GitHub に公開せず、Lambda の環境変数等で厳重に管理。
- **保守性**: ソースコード、基本設計書、パラメータシート、README、運用記録をすべてGitHub リポジトリで一元管理。
- **監視・運用性**: CloudWatch Logs を活用し、Lambda の実行ログ・エラーログを監視および原因調査できる構成とする。

---

## ３．システム構成・アーキテクチャ

### 3.1 全体構成図

```mermaid
graph TD
    User([ユーザー])
    LINE[LINE messaging API]
    APIGW[API Gateway]
    Lambda[AWS Lambda]
    DynamoDB[(DynamoDB)]
    CloudWatch[CloudWatch]
    EventBridge[EventBridge]

User <-->|LINEメッセージ送受信| LINE
LINE -->|Webhook / HTTPS| APIGW
APIGW -->|Trigger| Lambda
Lambda <-->|Read / Write| DynamoDB
Lambda -->|Log| CloudWatch
EventBridge -->|定期実行| Lambda

```
### 3.2 構成コンポーネント役割
1. **LINE Messaging API**: ユーザーインターフェース（支出入力、確認、通知受信）。
2. **Amazon API Gateway**: LINE Webhook リクエストを受信しLambdaへ安全に中継。
3. **AWS Lambda**: システムのコアロジック（入力パース、計算、アラート判定、DB 操作、LINE 応答）。
4. **Amazon DynamoDB**: 支出履歴、予算情報、アラート発報状態を保持するフルマネージドNoSQLデータベース。
5. **Amazon EventBridge**: 毎週1回の週次レポート（Weekly Report）送信のための定期実行トリガー。
6. **Amazon CloudWatch Logs**: システムの動作ログ、例外・エラーメッセージの記録および監視。

---

## ４．データモデル設計（DynamoDB）

### 4.1 支出テーブル（`expenses`）
| 属性名（Attribute） | 型（Type） | キー（Key） | 内容・例 |
| :--- | :--- | :--- | :--- |
| `user_id` | String | Partition Key | LINE ユーザーID（`123456...`）|
| `timestamp` | String | Sort Key | 登録日時（`2026-08-14T15:30:00Z`） |
| `category` | String | - | カテゴリ（`食費`,`日用品`,`娯楽`,等） |
| `amount` | Number | - | 金額（`650`,`1200`） |
| `memo` | String | - | 任意メモ（`ランチ`,`ドラッグストア`） |

### 4.2 予算テーブル（`budgets`）
| 属性名（Attribute） | 型（Type） | キー（Key） | 内容・例 |
| :--- | :--- | :--- | :--- |
| `user_id` | String | Partition Key | LINE ユーザーID |
| `year_month` | String | Sort Key | 対象年月（`2026-08`） |
| `income` | Number | - | 収入（`250000`） |
| `fixed_cost` | Number | -| 固定費（`80000`） |
| `planned_investment` | Number | - | 投資予定額（`10000`） |
| `other_cost` | Number | - | その他確定支出（`100000`） |
| `surplus_budget` | Number | - | 算出された余剰資金（`20000`） |

### 4.3 アラート状態管理テーブル（`alart_states`）
| 属性名（Attribute） | 型（Type） | キー（Key） | 内容・例 |
| :--- | :--- | :--- | :--- |
| `user_id` | String | Partition Key | LINE ユーザーID |
| `year_month` | String | Sort Key | 対象年月（`2026-08`） |
| `warning_sent` | Boolean | - | 🟡 WARNING 発報済みフラグ（`true` / `false`） |
| `critical_sent` | Boolean | - | 🔴 CRITICAL 発報済みフラグ（`true` / `false`） |

---

## ５．アラート・判定仕様

### 5.1 余剰資金・支出消化率の計算
$$\text{余剰資金} = \text{収入} - (\text{固定費} + \text{返済} + \text{投資} + \text{その他確定支出})$$
$$\text{支出消化率 (\%)} = \frac{\text{当月累計支出}}{\text{当月余剰資金}} \times 100$$

### 5.2 アラート条件と通知メッセージフォーマット

#### ① 🔵 weekly Report(週次レポート)
- **条件**: 毎週1回、指定日時（例：毎週日曜 20:00）に自動送信。
- **メッセージ内容**:
  ```text
  🔵 Weekly Spending Report

  今週の支出：¥8,420
  今月累計：¥62,300
  余剰資金：¥100,000
  支出消化率：62.3%

  残り：¥37,700

#### ② 🟡 WARNING(警告アラート)
- **条件**:支出消化率＞70% かつ `warning_sent == false`
- **メッセージ内容**:
  ```text
  🟡 WARNING

  今月の支出が余剰資金の70％を超えました。

  現在：72.0%
  累計支出：¥72,000
  残額：¥28,000

  購入前に現在の支出状況を確認してください。

#### ③ 🔴 CRITICAL(危険アラート)
- **条件**:支出消化率＞90% かつ `critical_sent == false`
- **メッセージ内容**:
  ```text
  🔴 CRITICAL

  今月の支出が余剰資金の90%を超えました。

  現在：91.0%
  累計支出：¥91,000
  残額：¥9,000

  今後の支出について再確認してください。

### 5.3 状態制御ロジック（再発報防止）
1. 支出登録時、当月の`surplus_budget` と累積 `amount` を取得し、消化率を計算。
2. 消化率が70%を超えた場合、`alart_states` の `warning_sent` を確認。
   * `false` の場合:🟡 WARNING メッセージを送信し、`warning_sent` を `true` に更新
   * `true` の場合:送信スキップ。
3. 90% を超えた場合も同様に `critical_sent` フラグを用いて制御。
4. 新しい月(`year_month`) の初回アクセス時、新しいレコードが作成されるために自動的にリセットされる。

### 5.4 LINE リッチメニュー仕様
画面下部に2分割の固定メニューを設置し、定期確認を簡略化、手動入力の負担を軽減する。

* レイアウト：1行・2項目
* ボタン配置・アクション：
  * 左ボタン（今月）：テキスト`今月`を送信し、当月利用状況を取得。
  * 右ボタン（ヘルプ）：テキスト`ヘルプ`を送信し、入力例のフォーマットを自動返答させる。
* 手入力対応：支出登録（「食費 ラーメン 1000」等）や余剰資金設定（「収入 200000 固定費 100000...」）はトーク画面から直接手入力で行う。

---

## ６．運用・障害対応設計

### 6.1 ログ設計(CloudWatch Logs)
- **Lambda 内で以下のレベル分けを行い、ログ出力を行う。**
  - **INFO**:正常受信、支出データ保存成功、計算結果、アラート判定結果。
  - **WARN**:パース不可能なフォーマットの入力受領（ユーザーへのフォーマット案内送信）
  - **ERROR**:API Gateway / DynamoDB / LINE API との通信エラー、認証エラー。

### 6.2 トラブルシューティングフロー

<table style="width:100%; border-collapse: collapse; text-align: center;"> 
  <tr> 
    <td colspan="2" style="padding: 8px;"><b>[ ユーザーからのエラー報告 / LINE応答なし ]</b></td> 
  </tr> 
  <tr> 
    <td colspan="2">│<br>▼</td> 
  </tr> 
  <tr> 
    <td colspan="2" style="padding: 8px;"><b>[ CloudWatch Logs を確認 ]</b></td> 
  </tr> 
  <tr> 
    <td colspan="2">┌───────────────────────┴───────────────────────┐</td> 
  </tr> 
  <tr> 
    <td style="width:50%; vertical-align:top; padding:10px;"> 
      <b>【Lambda 実行エラー】</b><br> 
      • パースエラー<br> 
      • ゼロ除算 (余剰資金未設定) 
    </td> 
    <td style="width:50%; vertical-align:top; padding:10px;"> 
      <b>【外部連携・アクセス権限エラー】</b><br> 
      • IAM ロール権限不足<br> 
      • LINE アクセストークン切れ 
    </td> 
  </tr> 
  <tr> 
    <td>│<br>▼</td> 
    <td>│<br>▼</td> 
  </tr> 
  <tr> 
    <td style="padding: 8px;"><b>コード修正</b></td> 
    <td style="padding: 8px;"><b>設定・権限の見直し</b></td> 
  </tr> 
  <tr> 
    <td colspan="2">└───────────────────────┬───────────────────────┘</td> 
  </tr> 
  <tr> 
    <td colspan="2">│<br>▼</td> 
  </tr> 
  <tr> 
    <td colspan="2" style="padding: 8px;"><b>[ GitHub へ修正内容を Commit/Push ]</b></td> 
  </tr> 
  <tr> 
    <td colspan="2">│<br>▼</td> 
  </tr> 
  <tr> 
    <td colspan="2" style="padding: 8px;"><b>[ OPERATION_LOG.md に障害内容と対応手順を記録 ]</b></td> 
  </tr> 
</table> 

