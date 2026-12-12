# Plus（有料プラン）の実装

要件：`product/requirements/subscription.md`、`category.md`、`group.md` R3、`access.md` R3（#43 で合意）。この計画は、作業が全部入ったら消す。

## 決まっていること

- 商品：App Store Connect のサブスクリプションのグループ「Plus」（ID 22696909）。`tateca.plus.monthly`（月 ¥400）、`tateca.plus.yearly`（年 ¥3,000）、1週間の無料お試し、家族共有なし、猶予期間なし。アプリの bundle ID は `com.moneyme.money-me-ios`。
- 無料の上限 5 は、iOS の Plus 対応版を App Store に出す日に本番の設定で切り替える。それまで本番は 9 のまま。テストは 5 で確かめる。
- API の追加は PdM が承認済み（2026-12-13）：購入の記録、Plus の状態、App Store からの通知の受け口、カテゴリの一覧・追加・名前の変更・削除、集計、取引の作成・更新・詳細・履歴のカテゴリ、拒否の「Plus 会員でない」。既存の応答は項目を足すだけで、今ある項目は変えない。
- 匿名の利用者も買える。

## 段取り

1. backend A：Plus（購入の記録、状態、通知、署名の検証）、group R3 の上限を Plus で判定（`UNLIMITED_GROUP_UID` をやめる）、access R3。main の AC の照合を直す。
2. backend B：カテゴリと集計（category の全 AC）。A と並行。
3. App Store Connect：期間・価格・お試し・表示名を画面で設定（API が商品の更新を断ったため手作業。PdM）。通知 V2 の URL を本番と Sandbox に設定。
4. iOS：StoreKit 2、購入画面（subscription R4）、カテゴリの入力、集計の画面。
5. 規約：tateca-web に利用規約・プライバシーポリシー・特定商取引法の表示を移し、有料の条項を足す。
6. 公開：iOS を審査に出す。通ったら本番の上限を 5 に切り替える。

## 気をつけること

- Apple の審査と TestFlight の購入は Sandbox の取引になる。本番のサーバーも Sandbox の取引を受け付ける必要がある。
- 管理者のアカウントは参加グループが 10 以上あり、`UNLIMITED_GROUP_UID` をやめると、Plus を買うまで新しいグループを作れない。
