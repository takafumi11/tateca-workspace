# Plus（有料プラン）の実装

要件：`product/requirements/subscription.md`、`category.md`、`group.md` R3、`access.md` R3（#43 で合意）、`auth-user.md` R10（#41、匿名から Apple ID への引き継ぎ）。この計画は、作業が全部入ったら消す。

## 決まっていること

- 商品：App Store Connect のサブスクリプションのグループ「Plus」（ID 22696909）。`tateca.plus.monthly`（月 ¥400）、`tateca.plus.yearly`（年 ¥3,000）、1週間の無料お試し、家族共有なし、猶予期間なし。アプリの bundle ID は `com.moneyme.money-me-ios`。
- 無料の上限 5 は、iOS の Plus 対応版を App Store に出す日に本番の設定で切り替える。それまで本番は 9 のまま。テストは 5 で確かめる。
- API の追加は PdM が承認済み（2026-12-13）：購入の記録、Plus の状態、App Store からの通知の受け口、カテゴリの一覧・追加・名前の変更・削除、集計、取引の作成・更新・詳細・履歴のカテゴリ、拒否の「Plus 会員でない」。既存の応答は項目を足すだけで、今ある項目は変えない。
- 匿名の利用者も買える。
- 匿名から Apple ID への引き継ぎ（auth-user R10）を Plus の版で入れる（PdM、2026-12-22）。匿名で買う人には、引き継がないと Plus とグループを失うことを示し、引き継ぎへ案内する（subscription R4-AC7）。要件は main に入った（#41・#47・#48）。backend の AC の照合は R10 を iOS が証明するものとして数える（backend #404）。

## 段取り

1. （済、#388）backend A：Plus（購入の記録、状態、通知、署名の検証）、group R3 の上限を Plus で判定（`UNLIMITED_GROUP_UID` をやめる）、access R3。main の AC の照合を直す。
2. （済、#389・#390）backend B：カテゴリと集計（category の全 AC）。A と並行。
2a. backend C：収益の KPI（plans/kpi.md の新規購入・お試しから有料への転換・解約・有効な会員・MRR）のために、`subscription_transactions` に列を足す（migration 8 以降、応答の形は変えない）。今の列では、月額か年額か（`productId`）、お試しかどうか（`offerType`）、自動更新を止めたか（renewal info の `autoRenewStatus`、DID_CHANGE_RENEWAL_STATUS は今は何も残さない）が分からず、MRR・転換・解約が出せない。あわせて、Plus の判定を `original_transaction_id` ごとの最新の取引で行う直しもここで入れる。
3. App Store Connect：期間・価格・お試し・表示名を画面で設定（API が商品の更新を断ったため手作業。PdM）。通知 V2 の URL を本番と Sandbox に設定。
4. iOS：StoreKit 2、購入画面（subscription R4）、カテゴリの入力、集計の画面、Apple ID への引き継ぎ（auth-user R10）。引き継ぎは Firebase のアカウントの紐付けで uid が変わらない見込みなので、backend の変更は要らないはず（作る前に確かめる）。
   - 上限の拒否（409 `USER.MAX_GROUP_COUNT_EXCEEDED`）は、iOS #248 からサーバーの文言をそのまま出している。R4-AC3 では、そこから購入画面へ進めるようにする。
   - オフライン表示（iOS #255）は端末のホームの写しを Firebase の uid で照合する。引き継ぎで uid が変わらず、写しが残ることを確かめる。
   - 取引の DTO の rate_setting・has_custom_rate・decimal_amount と通貨の decimal_digits（iOS #256・#257）は optional。カテゴリの項目も同じく optional で足す。
   - 計測（Firebase Analytics、iOS #249 の形。setUserID は SHA-256(uid)）：購入画面は `AnalyticsScreen` に `plusPaywall = "plus_paywall"` を足して `.trackScreen` を付け、どこから開いたかを `plus_paywall_open`（`source` は `group_limit` / `summary` / `settings`）で送る。購入は `plus_purchase_start`・`plus_purchase_complete`・`plus_purchase_cancelled`・`plus_purchase_failed`（どれも `product_id` だけ）、復元は `plus_restore`（`result`）。金額と取引 ID は送らない（Google Analytics の `purchase` や `logTransaction` は使わない）。収益の数字は DB の取引から KPI が出す。引き継ぎは `apple_id_link_offer`、`apple_id_link`（`result`）。KPI のセッション（b0・5f）と合意した名前（2026-12-23）。
   - 引き継ぎ（R10-AC9）はメールを変えないので、引き継いだあとも email は `anonymous-<uid>@firebase.com` のまま。KPI の has_email（backend #400）では Apple ID に引き継いだ人を見分けられない。KPI は引き継いだ人を `apple_id_link` のイベントで数える（plans/kpi.md、2026-12-23）ので、サーバーへの知らせは足さない。
5. 規約：tateca-web に利用規約・プライバシーポリシー・特定商取引法の表示を移し、有料の条項を足す。プライバシーポリシーに Better Stack を足し、「Privary Policy」の綴りを直す。
5a. App のプライバシー（ASC、API がないので PdM が画面で）：Plus の版で「購入 → 購入履歴」を足す。ユーザーに紐づく、目的は「App の機能」と「分析」（KPI が uid のハッシュで Plus の人数を数える）、トラッキングなし。1.49.0 の見直し（計測のユーザー ID・診断）と食い違わないようにする。
6. 公開：iOS を審査に出す。通ったら本番の上限を 5 に切り替える。提出の前に確かめること：
   - App Store の説明文とプロモーションテキストから「完全無料・広告なし・課金なし」（ja）、「Totally free – No ads, no fees, no subscriptions」「free and ad-free」（en）を消し、Plus があることに合わせて書き直す（そのままだと事実と違い、審査で断られる）。キーワードの「無料」「free」は、無料の範囲が残るので消さなくてよい。サブタイトル（ja「161通貨対応｜旅行・カップル・飲み会の立替精算」、en「Split costs in 161 currencies」）は 1.49.0 で新しくしたもので、変えなくてよい。
   - 商品（月額・年額）が `MISSING_METADATA` でなくなり、最初の版と一緒に審査に出す状態になっている。審査用のメモに、Plus の確かめ方とデモアカウントを書く。
   - App Store からの通知 V2 の URL が本番と Sandbox の両方に入っている。
   - App のプライバシーに「購入 → 購入履歴」が入っている（5a）。
   - 規約・プライバシーポリシーの URL が tateca.net を指している（5）。

## 気をつけること

- Apple の審査と TestFlight の購入は Sandbox の取引になる。本番のサーバーも Sandbox の取引を受け付けるので、TestFlight の購入で本番の Plus になる。審査のために残す。KPI（ops/kpi-daily）は environment が `Production` の取引だけを数えるので、Sandbox と手動の付与は入らない。
- 管理者のアカウントは backend #402（migration 5、environment `Manual`、期限 9999-12-31）で Plus にした。`UNLIMITED_GROUP_UID` は本番から消した（2026-12-22）。設定画面の有効期限（R4-AC6）では管理者に 9999 年が出る。iOS の日付の読み取りが 9999 年を受け付けることを確かめる。
- 本番の `FREE_GROUP_LIMIT` は 9。Plus の版の公開の日に 5 にする。
- 取引の形が Plus の作業のあいだに変わった：指定レート（backend #399、migration 6）と金額の小数（#405、migration 7、`decimal_amount` decimal(14,4)）。集計は取引ごとのレートで、小数のまま換算する（category R6-AC4・R6-AC10）。次の migration は 8。取引の応答のゴールデンには rate_setting・decimal_amount・decimal_digits が入っている。
- 本番の `transaction_obligations` には、メンバーが消えた行が5件ある。MySQL 9.6 以降は表を作り直す ALTER で既存の外部キーを確かめ直すので、この表を作り直す migration は先にこの5件を直す（直し方は PdM が決める）。#399・#405 は作り直さない形で避けた。
- iOS 1.48.0 は公開済み。1.49.0（Plus なし）は改善のセッションが進めている。Plus は 1.49.0 には入らない。
