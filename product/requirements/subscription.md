# Requirements Document — Plus（有料プラン）

## Introduction

Tateca は旅行・食事・イベントなど日常の割り勘シーンにおける共有費用を管理するアプリケーションである。
Plus は、個人が iOS アプリから App Store で購入する、自動更新の有料プラン（月額・年額）である。Plus 会員はグループ参加上限を受けず（group R3）、集計を見られる（category R5）。

代金の請求、自動更新、解約、返金の手続きは App Store が行う。システムは、App Store が署名した購入の情報と、App Store からの通知をもとに、だれがいつまで Plus 会員かを記録する。

## Out of Scope

- グループ単位の購入（1回の購入でグループのメンバー全員が使えるもの）
- 家族共有（購入した人の家族も使えるようにすること）
- App Store 以外での販売（Web での販売、オファーコード）
- Android など iOS アプリ以外からの購入

## Domain Definitions

- **購入の情報:** App Store が署名した、Plus の購入または更新の記録。購入のときに、購入した認証ユーザーと結び付けられる
- **有効期限:** 購入の情報が示す、Plus を使える期間の終わり。無料のお試し期間で購入したときは、お試し期間の終わり
- **App Store からの通知:** 自動更新・解約・返金などがあったときに、App Store からシステムへ送られる知らせ

## Dependency Notes

- 値段（月額 400 円・年額 3,000 円）、無料のお試し期間（1週間、1人1回まで）、家族共有を使わないことは App Store の設定で決まる。システムはこれらを判定しない
- 解約の受付、返金を認めるかどうか、更新の失敗のあとの扱いは App Store が決め、結果は App Store からの通知で届く
- App Store からの通知の受け口の認証は `access.md` R3 で定める
- 匿名の利用者も購入できる。Apple ID への引き継ぎ（`auth-user.md` R10）をしないまま匿名の認証アカウントを失うと、Plus は新しい認証アカウントへ復元できない（R1-AC3）。解約は Apple ID の設定からできる
- 更新の支払いに失敗したあとの猶予期間（Billing Grace Period）は使わない。支払いに失敗すると、Plus は有効期限で切れる（R2-AC3）

## Requirements

### R1: 購入の記録

**User Story:** Plus を購入した利用者として、購入した直後から Plus の機能を使いたい。また、端末を替えたときに購入を復元したい。

#### Acceptance Criteria

- **R1-AC1** GIVEN 要求者が App Store で Plus を購入し、購入の情報が要求者の認証ユーザーに結び付いている WHEN 購入の情報を送る THEN システム SHALL 要求者を、その購入の有効期限まで Plus 会員として扱う
- **R1-AC2** GIVEN 要求者が無料のお試し期間で Plus を購入した WHEN 購入の情報を送る THEN システム SHALL 要求者を、お試し期間の終わりまで Plus 会員として扱う
- **R1-AC3** GIVEN 購入の情報が要求者とは別の認証ユーザーに結び付いている WHEN 要求者が購入の情報を送る THEN システム SHALL 権限不足として拒否し、要求者の Plus の状態を変えない
- **R1-AC4** GIVEN 購入の情報が App Store の署名したものと確認できない、または Tateca の Plus の購入ではない WHEN 購入の情報を送る THEN システム SHALL 入力不備として拒否する
- **R1-AC5** GIVEN 要求者の購入の情報がすでに記録されている WHEN 同じ購入の情報を再び送る（購入の復元を含む） THEN システム SHALL 1回送ったときと同じ Plus の状態のままにする
- **R1-AC6** GIVEN 購入の情報の有効期限が過ぎている WHEN 要求者がその購入の情報を送る THEN システム SHALL 要求者を Plus 会員として扱わない

---

### R2: Plus の状態の確認

**User Story:** 利用者として、自分が Plus 会員かどうかと、いつまで使えるかを知りたい。

#### Acceptance Criteria

- **R2-AC1** GIVEN 要求者が Plus 会員である WHEN 自分の Plus の状態の取得を要求する THEN システム SHALL Plus 会員であることと有効期限を返す
- **R2-AC2** GIVEN 要求者が Plus を一度も購入していない WHEN 自分の Plus の状態の取得を要求する THEN システム SHALL Plus 会員でないことを返す
- **R2-AC3** GIVEN 要求者の最後の購入の有効期限が過ぎ、そのあと更新されていない WHEN 自分の Plus の状態の取得を要求する THEN システム SHALL Plus 会員でないことを返す

---

### R3: App Store からの通知の反映

**User Story:** Plus 会員として、自動更新・解約・返金の結果が、アプリを開かなくても正しく反映されてほしい。

#### Acceptance Criteria

- **R3-AC1** GIVEN 要求者が Plus 会員である WHEN 要求者の Plus が自動更新されたという App Store からの通知を受ける THEN システム SHALL 要求者を新しい有効期限まで Plus 会員として扱う
- **R3-AC2** GIVEN 要求者が Plus 会員である WHEN 要求者が自動更新を止めた（解約した）という App Store からの通知を受ける THEN システム SHALL 有効期限までは要求者を Plus 会員として扱う
- **R3-AC3** GIVEN 要求者が Plus 会員である WHEN 要求者の購入が返金されたという App Store からの通知を受ける THEN システム SHALL 有効期限の前であっても、要求者を Plus 会員として扱わない
- **R3-AC4** GIVEN App Store からの通知をすでに反映した WHEN 同じ通知を再び受ける THEN システム SHALL 1回受けたときと同じ Plus の状態のままにする
- **R3-AC5** GIVEN 要求者が Plus を購入したが、購入の情報をまだ送っていない WHEN その購入についての App Store からの通知を受ける THEN システム SHALL 要求者を、その購入の有効期限まで Plus 会員として扱う

---

### R4: iOS アプリの購入画面

**User Story:** 利用者として、何がいくらで、いつ請求され、どう解約できるかを確かめてから Plus を購入したい。

#### Acceptance Criteria

- **R4-AC1** GIVEN 利用者が Plus 会員でない WHEN iOS アプリで Plus の購入画面を開く THEN システム SHALL Plus で使えるようになること、月額と年額の価格と期間、自動更新されること、無料のお試し期間とその後に請求される価格、解約の方法を、購入の操作より前に表示する
- **R4-AC2** GIVEN 利用者が Plus の購入画面を開いている WHEN 画面を確認する THEN システム SHALL 利用規約とプライバシーポリシーへのリンクを表示する
- **R4-AC3** GIVEN 利用者が Plus 会員でない WHEN グループの作成または参加がグループ参加上限で拒否される THEN システム SHALL 上限の数と、Plus で上限がなくなることを示し、Plus の購入画面へ進めるようにする
- **R4-AC4** GIVEN 利用者が Plus 会員でない WHEN iOS アプリで集計を開こうとする THEN システム SHALL 集計が Plus の機能であることを示し、Plus の購入画面へ進めるようにする
- **R4-AC5** GIVEN 利用者が以前に同じ Apple ID で Plus を購入し、その有効期限が過ぎていない WHEN iOS アプリで購入の復元を行う THEN システム SHALL 利用者を Plus 会員として表示する
- **R4-AC6** GIVEN 利用者が Plus 会員である WHEN iOS アプリの設定を開く THEN システム SHALL Plus の有効期限と、解約を含む App Store の管理画面へ進む操作を表示する
- **R4-AC7** GIVEN 利用者が匿名でログインしている WHEN iOS アプリで Plus の購入画面を開く THEN システム SHALL 購入の操作を示したうえで、Apple ID に引き継がないとアプリの削除や機種の変更で Plus とグループを引き継げないことを表示し、Apple ID への引き継ぎ（`auth-user.md` R10）へ進めるようにする
