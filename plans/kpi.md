# KPI と利用の統計

利用者の操作をすべて数えられるようにし、KPI を毎日集計して Slack に送る。tateca.net の数字（App Store の評価と取引数）も、同じ集計から毎日更新する。この計画は、作業が全部入ったら消す。

公開のリポジトリなので、実際の件数・売上・鍵・ID はここに書かない。

## 決まっていること（2026-12-21 に PdM と合意）

- 集める先は Google Cloud の BigQuery。集計値ではなく元の行を貯め、KPI は SQL で定義する。KPI を後から足しても、過去にさかのぼって計算できる。
- 毎朝の要約は Slack に投稿する。
- KPI は広めに取る（獲得、利用、定着、広がり、収益、品質）。KPI のほかに、利用者の操作は種類ごとに全部数えられるようにする。
- tateca.net の数字は、コードを書き換えずに毎日変わるようにする。
- 費用は無料枠に収める。課金のアカウントは紐付ける（サンドボックスのままだと表が 60 日で消えるため）。予算のアラートをかける。
- API と CLI で進める。人の手が要るのは、課金・同意・アカウントの作成だけにする。
- ソースをまたいで人を突き合わせる鍵は、uid の SHA-256（小文字の16進）。生の uid は DB の外に出さない。iOS が Better Stack に送る `user_hash`、Firebase Analytics の user ID、BigQuery の写しは、どれもこの値。

## いまのデータ源と足りないもの

| データ源 | いま取れるもの | 足りないもの・足す作業 |
|---|---|---|
| 本番 DB（Railway の MySQL） | 利用者、グループ、メンバー、取引、義務の行と作成日時。最終ログイン日時 | 外から読めない。最終ログイン日時は最新の1件だけ → 毎日の写しを貯めて、日ごとの利用者数を出す |
| backend のログ（Better Stack） | すべてのリクエストの endpoint、status、latency | **uid が入っていない** → 誰の操作か数えられない。**保存は約3日** → 毎日 BigQuery に写す（どちらも段取り 4 で済み） |
| iOS のログ（Better Stack） | 起動、ログイン、グループの切り替え、API の呼び出し、失敗（uid、端末、版つき） | v1.47.0 の後に入ったため、本番には次の版から届く |
| Firebase Analytics（iOS） | 自動のイベント（初回起動、セッション）と、エラーのイベント1種類 | 画面の表示と、API を呼ばない操作（購入画面を開く、招待を共有する等）を送っていない。`setUserID` をしていないので DB と突き合わせられない。BigQuery に書き出していない |
| Firebase Crashlytics（iOS） | クラッシュ | BigQuery に書き出していない |
| tateca.net（Web） | なし | 招待ページの表示と App Store への遷移を数えていない。招待の流れの入り口なので足す |
| App Store Connect | 版、レビュー（今の鍵で読める）、公開の評価（鍵なしで読める） | 売上レポートには vendor 番号が要る。分析レポート（表示回数、ダウンロード、転換率、クラッシュ）は Admin の鍵で一度だけ申し込む |

## 構成

```
本番 DB ──(Railway の cron。中のネットワークから読む)──┐
Better Stack の前日のログ（backend、iOS）─────────────┤
Firebase Analytics・Crashlytics（標準の書き出し）──────┼─→ BigQuery の生データ
App Store の売上・分析・レビュー（Cloud Run ジョブ）───┘        │
                                        スケジュールしたクエリ ─┤→ KPI の表・操作の表
                                                              ├→ Cloud Run ジョブ → Slack（毎朝）
                                                              ├→ 公開の stats.json → tateca.net
                                                              └→ Looker Studio（必要になったら）
```

- 本番 DB の写しは、Railway の cron（tateca-backend の `ops/kpi-daily`。`db-backup` と同じ形）で毎日 00:10 JST に取る。名前・メールアドレス・グループ名・取引名・グループが作ったイベント（以前のカテゴリ）の名前・招待トークンは写さない。uid はハッシュにして写し、メンバーの UUID はそのまま写す。メールは「Sign in with Apple で作ったか」の真偽だけにする（匿名のアカウントには `@firebase.com` の仮のメールが入っている）。
- BigQuery への書き込みは load ジョブ（無料）で行う。表は日付で分ける。
- 集計の日の区切りは JST。
- BigQuery のデータセットは本人とジョブのサービスアカウントだけが読める。公開するのは `stats.json` の数字（LP に出している取引数と App Store の評価）だけ。公開のバケットは、名前を知っているファイルだけ読める（一覧は出ない）。

## 数える指標

KPI（毎日）:

- 獲得: 新しい利用者（匿名・Apple ID 別。匿名から Apple ID に引き継いでもメールは変わらないので、引き継いだ人はメールの真偽では見分けられない。`apple_id_link` のイベントで数える）、ダウンロード、App Store の表示から入手への転換率
- 利用: DAU・WAU・MAU、新しいグループ、新しい取引（立替・返済）、取引があったグループ
- 定着: 新しい利用者の 1・7・30 日後の継続率（始めた週ごと）
- 広がり: 招待で参加した人数、招待ページの表示から参加までの割合
- 収益: 応援（設定から送る消耗型のアプリ内課金。500円・1000円・3000円の3段階（`tateca.support.cafe`・`lunch`・`dinner`）で、何度でも送れる）の件数（段階ごと）と、Apple から受け取る額。サーバーには記録しないので、App Store の売上レポートの SKU（段階ごとの product_id）から数える。返金は負の件数で入る。2026-12-27 に PdM が Plus（サブスクリプション）をやめ、応援に替えた。Plus の写しと列は kpi-daily から外し、BigQuery の過去の写し（管理者の付与の1件だけ）も消した
- 品質: API の 5xx の率と p95、クラッシュしなかった利用者の割合、App Store の評価

北極星の指標は「週に取引を記録したグループ数」。

操作の統計: 利用者の操作を1行1件で持つ表を作り、操作の種類×日で数える。中身は backend のリクエスト（endpoint ごと）と iOS のイベント（画面、API を呼ばない操作）を合わせたもの。

## 段取り

各段の「PdM」は人の手が要る作業。それ以外は API と CLI で進め、クラウドの資源を作る・本番に出す操作は、その都度承認を取ってから実行する。✅ は済んだもの。

1. **土台** ✅（2026-12-21〜22）
   - ✅ PdM: 課金のアカウントを Firebase のプロジェクトに紐付けた。開発用のアドレスに Owner を付けた。
   - ✅ API: BigQuery のデータセット（生データと KPI、東京）、ジョブ用のサービスアカウント（クエリの実行と2つのデータセットへの書き込みだけ）、月の予算のアラートを作った。
   - ✅ PdM: Slack のアプリと Incoming Webhook を作った。投稿先は KPI 専用のチャンネル。
2. **本番 DB → BigQuery → Slack** ✅（2026-12-22 から毎日）
   - ✅ 本番 DB に SELECT だけの利用者を手で作った。パスワードは Railway の変数にだけある。
   - ✅ Railway の cron `kpi-daily` が、写し・KPI の計算・Slack への投稿をする。Better Stack の heartbeat（1日ごと、猶予1時間）で、止まったらメールが来る。
   - ✅ まとめの各行に前日比と先週比を付けた（2026-12-23）。比べる日のデータがない間は、その比較だけ出さない。
   - ✅ 新規の継続率（始めた週ごと、1・7・30 日後）の表を毎日作り直す（2026-12-25）。その日に来たかは、DB の最終ログインの写しと、API と iOS のログの `user_hash` で見る。全員がその日を迎えた週だけ Slack に出す。
3. **tateca.net の数字** ✅（2026-12-22）
   - ✅ `kpi-daily` が公開の `stats.json`（取引数、App Store の評価と件数）を Cloud Storage に書く。tateca.net は1時間ごとに読み直し、読めないときは手で書いた値を出す。
   - ✅ 新しいレビューを BigQuery に貯め、毎朝 Slack に流す（2026-12-22）。LP に載せるかは人が選ぶ。
4. **Better Stack のログ → BigQuery** ✅（2026-12-25 から毎日）
   - ✅ `kpi-daily` が毎晩、前々日の backend の request のログと iOS のイベントを写す（前日の分はまだ Better Stack の保管に移りきっていないため）。読み取り専用の接続を使う。/health と生の path は写さない。
   - ✅ backend の request のログに、uid のハッシュ（`user_hash`）と、route の型の path（`/auth/users/{uid}` など。生の uid が残らない）を足した（2026-12-24 にデプロイ）。
   - ✅ 操作の表（日×データ源×操作の種類で、件数・人数・失敗・p95）を毎日作る。データ源は Analytics のイベント（画面は `screen_view:<画面名>`）、API の endpoint、iOS のイベント。Analytics は届いた後も3日間変わるので、直近の4日を毎回作り直す。
   - ✅ Slack のまとめに、API のリクエスト数・5xx の率・p95 の行を足した。
5. **Firebase**
   - ✅ PdM: Analytics（毎日の書き出し、広告 ID なし）と Crashlytics を BigQuery につないだ（東京）。
   - ✅ iOS（1.49.0）: `setUserID` に uid のハッシュを入れた。主な画面の表示（`screen_view`）と、招待の共有（`share`、送り先のアプリつき。閉じたら `share_cancelled`）を送る。広告の個人化を止め、広告 ID を読まない Firebase にした。
   - ✅ iOS（1.49.0）: 立替の作成と編集の画面（`loan_create`、`loan_edit`）。オフラインで作成のボタンが断られたときは数えない。
   - ✅ iOS（1.49.0）: どのビルドでもイベント名に `debug_` が付いていた。Debug のビルドだけに付くよう直した。シミュレータのテストの分は `debug_` のまま本番の Analytics に届くので、集計では `debug_` の名前を除く。それより前の版の数字は、`debug_` の名前で見る。
   - ✅ `kpi-daily` のサービスアカウントに、Analytics の書き出しのデータセットの読み取りを付けた。
   - 残り: 応援のイベント（2026-12-28 に課金のセッションと合意）。設定の応援の画面は `screen_view`（`screen_name` = `support`）、送る操作は `support_purchase_start`・`support_purchase_complete`・`support_purchase_cancelled`・`support_purchase_failed`。パラメータは `product_id` と `store_environment`（StoreKit の Production・Sandbox・Xcode）だけで、金額と取引 ID は送らない。TestFlight のビルドも決めた名前で送るので、Sandbox の分は `store_environment` で除く。`support_purchase_complete` は StoreKit で検証済み（verified）になった時点。
6. **App Store Connect**
   - ✅ PdM: vendor 番号と、売上と分析レポートを読む鍵（Sales と Access to Reports）を用意した。分析レポートは一度きりの Admin の鍵で申し込み（継続して出るもの）、その鍵はすぐ無効にした。
   - ✅ `kpi-daily` が毎晩、直近3日分の売上レポート（日ごとの概要）を写す（2026-12-26 から）。Slack に新規ダウンロード（うち日本）、再ダウンロード、アップデート、アプリ内課金（更新と返金を含む）の行を出す。
   - 残り: 分析レポート（表示回数、転換率など）の写し。最初のレポートが出てから作る。
7. **Web**（PdM の判断で後回し）: 招待ページの表示と App Store への遷移を数える（GA4 を Firebase 経由で入れ、同じ BigQuery に書き出す案が第一候補）。

8. **通知の整理** ✅（2026-12-23）
   - ✅ PdM: Slack のチャンネルを3つに分けた。KPI のまとめは KPI 専用のチャンネル、App Store のレビューと TestFlight のお知らせは App Store 用のチャンネル、障害は障害用のチャンネル。
   - ✅ 障害用のチャンネルには、Better Stack（本番 API の監視と、毎晩の集計の heartbeat）と Crashlytics（新しい致命的なクラッシュ、回帰、急増）が送る。
   - ✅ API: Better Stack に本番 API の監視を足した（3分ごと、3つの地域から）。

## 決めたこと

- 本番 DB の読み取り専用のユーザーは手で作った（SELECT だけ）。migration にするとパスワードがリポジトリに入るため。
- App Store の「App のプライバシー」は、操作の統計に合わせて PdM が直した（ユーザーに紐付く、トラッキングには使わない）。プライバシーポリシーは tateca-web に移すときに合わせる。
