# Requirements Document — 応援

## Introduction

Tateca は旅行・食事・イベントなど日常の割り勘シーンにおける共有費用を管理するアプリケーションである。
応援は、Tateca を気に入った利用者が、iOS アプリの設定から運営者にお金を送る仕組みである。金額は決まった段階から選び、何度でも送れる。応援しても、使える機能は変わらない。代金の請求と返金は App Store が行う（App Store のアプリ内課金）。

## Scope

- iOS アプリの設定からの応援の表示
- 応援の送信と、その結果の表示

### Out of Scope

- 応援の記録（サーバーは応援を記録せず、だれが応援したかも残さない）
- 応援した利用者への特典（機能、表示の印）
- 返金（App Store が扱う）、購入の復元
- App Store 以外での応援（Web での支払いなど）
- Android など iOS アプリ以外からの応援

## Domain Definitions

- **応援の段階:** 利用者が選べる金額の段階。カフェ（500円）・ランチ（1000円）・ディナー（3000円）の3つ。App Store に、段階ごとに別のアプリ内課金の商品として登録する
- **応援の送信:** 利用者が段階を選び、App Store の支払いの確認を終えること

## Dependency Notes

- 値段は App Store の設定で決まり、国・地域ごとの値段は App Store が決める。iOS アプリは App Store から受け取った値段を表示する
- 応援の送信の認証と支払いの確認は App Store が行う。保護者の承認待ち（承認と購入のリクエスト）も App Store が扱う
- 匿名でも Apple ID でも、ログインの方法にかかわらず送れる

## Requirements

### R1: 応援の表示

**User Story:** Tateca を気に入った利用者として、アプリの設定から運営者を応援したい。いくら送るかと、送っても使える機能は変わらないことを確かめてから送りたい。

#### Acceptance Criteria

- **R1-AC1** GIVEN 利用者がログインしている WHEN iOS アプリの設定を開く THEN システム SHALL 応援へ進む操作を表示する
- **R1-AC2** GIVEN 利用者が応援を開いた WHEN 画面を確認する THEN システム SHALL すべての応援の段階を、App Store から受け取った値段とともに表示する
- **R1-AC3** GIVEN 利用者が応援を開いた WHEN 画面を確認する THEN システム SHALL 応援は任意であり、送っても使える機能は変わらないことを表示する
- **R1-AC4** GIVEN App Store から応援の段階の値段を受け取れない WHEN 利用者が応援を開く THEN システム SHALL 応援を送れないことを伝え、もう一度読み込めるようにする

---

### R2: 応援の送信

**User Story:** 利用者として、選んだ金額で応援を送り、送れたかどうかを知りたい。

#### Acceptance Criteria

- **R2-AC1** GIVEN 利用者が応援の段階を選んだ WHEN App Store の支払いの確認が終わる THEN システム SHALL お礼の画面を表示する
- **R2-AC2** GIVEN 利用者が応援の段階を選んだ WHEN 利用者が App Store の支払いの確認を取り消す THEN システム SHALL お礼の画面もエラーも表示せず、応援の画面に戻す
- **R2-AC3** GIVEN 利用者が応援の段階を選んだ WHEN App Store の支払いが失敗する THEN システム SHALL 応援を送れなかったことを伝える
- **R2-AC4** GIVEN 利用者が応援の段階を選んだ WHEN App Store の支払いが保護者の承認待ちになる THEN システム SHALL 承認されると応援が送られることを伝える
- **R2-AC5** GIVEN 利用者が一度応援を送った WHEN 再び応援の段階を選ぶ THEN システム SHALL 1回目と同じく応援を送れるようにする
