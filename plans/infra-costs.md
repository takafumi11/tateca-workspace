# インフラの費用の見張り

インフラの課金を見張る。毎月の額を内訳つきで Slack に送り、上限を超えたら知らせ、1,000 円を超えたら止める。この計画は、作業が全部入ったら消す。

公開のリポジトリなので、実際の金額・アカウントの ID・鍵はここに書かない。

## 決まっていること（2026-12-23・24 に PdM と合意）

- インフラを1つにまとめることはしない。いま使っているサービスはそのまま使う。
- 通知の先は Slack の `#tateca-costs`。止めたときは `#tateca-alerts` にも送る。
- **毎月のまとめ:** 前の月の額を、サービスごとに内訳つきで送る。
- **1段目（通知だけ）:** サービスごとの今月の額が上限を超えたら送る。上限は、Vercel と Better Stack が 0 円、Google Cloud・AWS・Cloudflare が「限りなく 0 円」（100 円で始める）。
- **2段目（止める）:** Railway を除いた今月の合計が 1,000 円を超えたら、止められるものを止める。アプリが止まっても構わない。請求のデータは遅れて届くので、1,000 円を少し超えてから止まることがある。
- Railway は、見張りの対象にも止める対象にもしない。毎月のまとめには額を載せる。
- PR 環境（`pr-<番号>`）が長く残ったときの通知は、tateca-backend の `ops/pr-envs` に入れた。

## サービスごとの扱い

| サービス | 額の読み方 | 2段目の止め方 |
|---|---|---|
| Google Cloud | 請求の BigQuery への書き出し（標準の使用料金） | プロジェクトから請求先のアカウントを外す。BigQuery、公開バケット、Analytics の書き出しが止まる |
| AWS | Budgets（今月の実績。無料）。毎月の内訳は Cost Explorer（月に1回） | 為替の Lambda の同時実行数を 0 にして、EventBridge のルールを止める |
| Cloudflare | 請求の履歴の API（月ごとの請求） | 止める仕組みがないので、通知だけ。今月の額は月が終わるまで分からない |
| Railway | 請求の API（毎月のまとめだけ） | 対象外 |
| Vercel、Better Stack | 支払い方法がない無料プランなので、課金されない | 不要 |

## 構成

```
EventBridge（6 時間ごと・毎月 1 日 09:00 JST）
  └→ AWS Lambda「費用の見張り」（tateca-infrastructure の CDK）
       ├─ AWS Budgets / Cost Explorer（同じアカウントの IAM ロール）
       ├─ Google Cloud の BigQuery（Workload Identity 連携。鍵を置かない）
       ├─ Cloudflare・Railway の API（鍵は SSM Parameter Store の SecureString）
       └→ Slack（ボットのトークンで chat.postMessage）
```

- 置き場所を AWS Lambda にするのは、無料枠に収まり、パブリッククラウドの練習にもなるから。Google Cloud には、AWS のロールから鍵なしでつなぐ。
- 同じ月に同じ通知を何度も送らないように、送ったことを SSM のパラメーターに残す。
- 円とドルの換算は、決めた値（1 ドル 160 円）を使う。高めにしておけば、上限を超えたのに通知が来ない、ということは起きない。

## 進め方

1. **毎月のまとめと 1段目の通知**（tateca-infrastructure の PR。マージはデプロイなので PdM に聞く）。Google Cloud とつなぐ設定（Workload Identity とサービスアカウント）は、何度流しても同じ結果になるスクリプトにして、同じ PR に入れる。
2. **2段目の止める仕組みと、戻し方**（tateca-infrastructure の PR。同じく PdM に聞く）。本番で試すことはしない。Google Cloud は使い捨てのプロジェクトで請求先を外して試し、AWS はドライランで試す。戻し方の手順は、止める仕組みと同じ PR で書く。
3. 全部が入ったら、この計画を消す。
