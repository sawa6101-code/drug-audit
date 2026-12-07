# 処方箋の用量チェック（iOSアプリ版）

処方箋の写真から薬剤名と用量を読み取り、体重・年齢あたりの用量の適否を判定するアプリの、ネイティブiOSアプリ版プロジェクトです。
中身はWeb版（Capacitorでラップ）と共通で、判定データは `www/drugs.json`（53件、要確認27件）です。

- アプリ名：処方箋の用量チェック
- バンドルID：jp.sawa6101.drugcheck
- Web版（PWA）：https://sawa6101-code.github.io/drug/rx-check/

## 現在の状態

- Capacitorプロジェクトの作成と、GitHub Actions（Mac）での署名なしビルド確認の仕組みまで準備済み。
- TestFlightで自分のiPhoneに入れるには、Apple Developer Program（有料）への登録が必要です。TestFlightもApp Store Connectの仕組みを使うため、登録なしでは使えません。

## さわさんの手順

1. Apple Developer Program に登録する
   - https://developer.apple.com/programs/ から申し込み（年額12,800円、Apple IDと本人確認が必要。反映まで1〜2日かかることがあります）
2. 登録が終わったら、まどかに教えてください
   - 次に必要な証明書・APIキーの作成と、GitHub Secretsへの登録を順番に案内します
3. その後、署名つきビルドとTestFlightへのアップロードを自動化し、iPhoneのTestFlightアプリからインストールできるようになります

## メモ

- App Storeでの一般公開は想定していません（医療に近い内容のため審査が厳しく、自分用のTestFlight配布が現実的です）。
- 開発者登録は1年ごとの更新が必要です。証明書も期限があるため、切れる前に更新手順を案内します。
- 写真の読み取り（OCR）は現状ブラウザ方式（Tesseract.js）です。ネイティブ化の次の段階で、iPhone標準の文字認識（Vision）への置き換えを検討します。
