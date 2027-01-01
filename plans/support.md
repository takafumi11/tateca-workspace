# 応援（iOS 1.51.0）

iOS アプリの設定から、運営者に応援（App Store の消耗型のアプリ内課金）を送れるようにする。要件は `product/requirements/support.md`。この計画は、1.51.0 が配信されたら消す。

## 決まっていること（2026-12-27〜28 に PdM と合意）

- Plus（サブスクリプション）はやめた。backend のコード・API・テーブルは消し、App Store Connect の Plus の商品も消した。
- グループの上限は全員 10。運営者のアカウントだけ、サーバーの設定で上限から外す。
- 応援の段階は、カフェ（500円）・ランチ（1000円）・ディナー（3000円）の3つ。何度でも送れる。好きな金額は、App Store の仕組み上できない。
- 応援しても機能は増えない。送ったあとはお礼の画面だけで、サーバーには何も記録しない。件数と売上は、KPI が App Store の売上レポートから数える（`plans/kpi.md`）。
- 1.51.0 に入れる。1.50.0 の審査が通るまで、iOS の main にはマージしない。

## 済んだこと

- 要件: workspace #61（Plus をやめ、応援を足す）、#63（段階と金額）。
- backend: #428（Plus のコードと API を消し、上限を 10 にする）、#430（Plus のテーブルを消す migration 10）。本番の `FREE_GROUP_LIMIT` と `UNLIMITED_GROUP_UID` も設定済み。
- KPI: backend #426（kpi-daily から Plus を外し、応援を App Store の売上レポートから数える）。
- App Store Connect: `tateca.support.cafe`・`tateca.support.lunch`・`tateca.support.dinner` を消耗型で作った。表示名（日本語・英語）、日本を基準にした価格、全地域での販売まで設定済み。

## 残っている作業

1. iOS（1.51.0）
   - `MARKETING_VERSION` を 1.51.0 に上げる。
   - StoreKit 2 で3つの商品を読み、設定に応援の入口、応援の画面、お礼の画面を足す。取り消し・失敗・保護者の承認待ちも扱う（support R1、R2）。
   - 取引は検証できたら `finish()` する。消耗型なので、復元は扱わない。
   - Analytics: 画面 `support`。イベントは `support_purchase_start`・`support_purchase_complete`・`support_purchase_cancelled`・`support_purchase_failed`。パラメータは `product_id` と `store_environment` だけ。complete は StoreKit の検証が通ったときに送る。
   - ブランチを PdM に渡し、実機（Sandbox）で試してもらう。
2. App Store Connect（1.51.0 を出すとき）
   - 3つの商品に、審査用のスクリーンショット（応援の画面）を付ける。1.51.0 の審査に商品を含めて出す。
   - 1.51.0 の版の文言を直す（応援があると「課金なし」は正しくなくなる）。
     - ja 説明文: 「【完全無料】広告なし・課金なし・無料で安心」→「【無料】広告なし・すべての機能を無料で使える（応援は任意）」
     - ja 宣伝文: 「完全無料・広告なし」→「無料・広告なし」
     - en 説明文: 「Totally free – No ads, no fees, no subscriptions」→「Free – No ads, no subscriptions. Every feature is free; tips are optional」
     - en の宣伝文（free and ad-free）とキーワードは、そのままで正しい。
   - App Privacy: サーバーにもアプリにも購入の記録を残さないので、「購入」のデータは集めない扱いのままにする。Firebase Analytics の応援のイベントが、購入の履歴に当たるかは出す前に確かめる。
   - App Store のサーバー通知（Version 2）は、AWS の Lambda（tateca-infrastructure の `TatecaStoreNotificationsStack`）で受ける。応援の購入・返金を、届いたときに Slack に知らせるだけで、何も記録しない。URL は本番と Sandbox の両方に設定済み（2026-12-31）。件数と売上の正本は、今までどおり売上レポート。
3. 1.51.0 が配信されたら、KPI セッションが売上レポートの SKU を確かめる。この計画を消す。
