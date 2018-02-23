### プッシュ通知（iOS用）
ニフクラ mobile backendのプッシュ通知機能を利用する
* APNs（Apple Push Notification Service）の設定と証明書の取得
  * アプリを登録する
    * App ID Description : APP IDの入力
    * Bundle ID : Bundle Identifierの入力
    * Push Notificationを有効にする
  * 証明書を作成する
    * 開発用：Apple Push Notification service SSL (Sandbox) を選択
    * 本番用：Apple Push Notification service SSL (Sandbox & Production) を選択
      * 本来は開発用と本番用を兼ねた証明書ですが、ニフクラ mobile backendに設定する場合は本番用として設定する。
  * CSRファイルのアップロード
  * 証明書をダウンロード
  * 証明書を.p12形式に変換する
    * 証明書をダブルクリックすると、キーチェーンアクセスが開く
    * 証明書を書き出す(.p12形式)
    * パスワードを設定せずに保存
    * 書き出された.p12形式のファイルを、mobile backendに設定する
* ニフクラ mobile backendでの設定
  * プッシュ通知の有効化
  * APNs用証明書のアップロード
* アプリでの設定
  * ニフクラ mobile backendのiOS SDKのインストールと初期化
    * 未実施の場合は[クイックスタート](http://mb.cloud.nifty.com/doc/current/introduction/quickstart_ios.html)を参照
  * PUSH通知のための各種コーディング

[参考](http://mb.cloud.nifty.com/doc/current/push/basic_usage_ios.html#%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A7%E3%81%AE%E8%A8%AD%E5%AE%9A)