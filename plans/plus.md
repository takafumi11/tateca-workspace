# Plus（有料プラン）の実装

要件：`product/requirements/subscription.md`、`category.md`、`group.md` R3、`access.md` R3（#43 で合意）、`auth-user.md` R10（#41、匿名から Apple ID への引き継ぎ）。この計画は、作業が全部入ったら消す。

## 決まっていること

- 商品：App Store Connect のサブスクリプションのグループ「Plus」（ID 22696909）。`tateca.plus.monthly`（月 ¥400）、`tateca.plus.yearly`（年 ¥3,000）、1週間の無料お試し、家族共有なし、猶予期間なし。アプリの bundle ID は `com.moneyme.money-me-ios`。
- 無料の上限 5 は、iOS の Plus 対応版を App Store に出す日に本番の設定で切り替える。それまで本番は 9 のまま。テストは 5 で確かめる。
- API の追加は PdM が承認済み（2026-12-13）：購入の記録、Plus の状態、App Store からの通知の受け口、カテゴリの一覧・追加・名前の変更・削除、集計、取引の作成・更新・詳細・履歴のカテゴリ、拒否の「Plus 会員でない」。既存の応答は項目を足すだけで、今ある項目は変えない。
- 匿名の利用者も買える。
- 匿名から Apple ID への引き継ぎ（#41）を Plus の版で入れる（PdM、2026-12-22）。匿名で買う人には、引き継がないと Plus とグループを失うことを示し、引き継ぎへ案内する（subscription R4-AC7 を書き換える。#41 と一緒にマージする）。

## 段取り

1. （済、#388）backend A：Plus（購入の記録、状態、通知、署名の検証）、group R3 の上限を Plus で判定（`UNLIMITED_GROUP_UID` をやめる）、access R3。main の AC の照合を直す。
2. （済、#389・#390）backend B：カテゴリと集計（category の全 AC）。A と並行。
3. App Store Connect：期間・価格・お試し・表示名を画面で設定（API が商品の更新を断ったため手作業。PdM）。通知 V2 の URL を本番と Sandbox に設定。
4. iOS：StoreKit 2、購入画面（subscription R4）、カテゴリの入力、集計の画面、Apple ID への引き継ぎ（auth-user R10）。引き継ぎは Firebase のアカウントの紐付けで uid が変わらない見込みなので、backend の変更は要らないはず（作る前に確かめる）。
5. 規約：tateca-web に利用規約・プライバシーポリシー・特定商取引法の表示を移し、有料の条項を足す。
6. 公開：iOS を審査に出す。通ったら本番の上限を 5 に切り替える。

## 気をつけること

- Apple の審査と TestFlight の購入は Sandbox の取引になる。本番のサーバーも Sandbox の取引を受け付ける必要がある。
- 管理者のアカウントは参加グループが上限に達している。改善のセッションが、migration で手動の Plus（期限は遠い先の日付）を付ける（2026-12-22）。済んだら本番の Railway から古い `UNLIMITED_GROUP_UID` を消す。
- 本番は Sandbox の取引も Plus と数えるので、TestFlight の購入で本番の Plus になる。審査のために残す。
- 1.49.0 の #40（金額の小数）は金額の列を int から変える。集計（`internal/transaction/summary.go` の `inYen`）も小数に合わせて直す必要がある。また本番の `transaction_obligations` には、メンバーが消えた行が5件ある。MySQL 9.6 以降は表を作り直すときに既存の外部キーを確かめ直すので、この表の ALTER は先にこの5件を直さないと失敗する（migration 4 と同じ型）。migration の番号は、管理者の付与と #40 で重ならないようにする。
