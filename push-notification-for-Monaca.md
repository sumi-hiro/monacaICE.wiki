### プッシュ通知（Monaca用）
[参考](http://mb.cloud.nifty.com/doc/current/push/basic_usage_monaca.html#/Monaca/)
* mobile backend 側の設定
  * [プッシュ通知(iOS)](https://github.com/sumi-hiro/monacaICE/wiki/push-notification)の「アプリでの設定」以前までを実施する　←たぶん
* Monaca 側の設定
  * プッシュ通知受信用プラグインの組み込み方
  1. Monaca IDEで、プラグインを組み込みたいプロジェクトを開いてください。
  2. Monaca IDEの設定で、Cordovaプラグインの管理を選択します。
  3. プラグインの一覧から「Nifty (ncmb-push-monaca-plugin )」を有効にしてください。
  4. 以下を参考にinstallation登録とプッシュ通知受信時のコールバックの登録を行ってください。
```
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, height=device-height, initial-scale=1, maximum-scale=1, user-scalable=no">
    <script src="components/loader.js"></script>
    <link rel="stylesheet" href="components/loader.css">
    <link rel="stylesheet" href="css/style.css">
    <script>
            document.addEventListener("deviceready", function()
            {
                // プッシュ通知受信時のコールバックを登録します
                window.NCMB.monaca.setHandler
                (
                    function(jsonData){
                        // 送信時に指定したJSONが引数として渡されます
                        alert("callback :::" + JSON.stringify(jsonData));
                    }
                );

                var successCallback = function () {
                    //端末登録後の処理
                };
                var errorCallback = function (err) {
                    //端末登録でエラーが発生した場合の処理
                };
                // デバイストークンを取得してinstallation登録が行われます
                // ※ YOUR_APPLICATION_KEY,YOUR_CLIENT_KEYはニフクラ mobile backendから発行されたAPIキーに書き換えてください
                // ※ YOUR_SENDER_IDはFCMでプロジェクト作成時に発行されたSender ID(送信者ID)に書き換えてください
                window.NCMB.monaca.setDeviceToken(
                    "YOUR_APPLICATION_KEY",
                    "YOUR_CLIENT_KEY",
                    "YOUR_SENDER_ID",
                    successCallback,
                    errorCallback
                );

                // 開封通知登録の設定
                // trueを設定すると、開封通知を行う
                window.NCMB.monaca.setReceiptStatus(true);

                alert("DeviceToken is registed");
            },false);

            function getInstallationId() {
                // 登録されたinstallationのobjectIdを取得します。
                window.NCMB.monaca.getInstallationId(
                    function(id) {
                        alert("installationID is: " + id);
                    }
                );
            }
    </script>
</head>
<body>
    <h1>PushNotification Sample</h1>
    <br/><br/>
    <input type="button" onClick="getInstallationId()" value="getInstallationID" />
</body>
</html>
```

* プッシュ通知の送信
```
var ncmb = new NCMB("YOUR_APPLICATIONKEY","YOUR_CLIENTKEY");
var push = new ncmb.Push();
push.set("immediateDeliveryFlag", true)
    .set("message", "Hello, World!")
    .set("target", ["ios", "android"]);

push.send()
    .then(function(push){
      // 送信後処理
     })
    .catch(function(err){
       // エラー処理
     });
```
* プッシュ通知の検索
```
var ncmb = new NCMB("YOUR_APPLICATIONKEY","YOUR_CLIENTKEY");
ncmb.Push.equalTo("target","ios")
    .fetchAll()
    .then(function(pushs){
       for (var i = 0; i < pushs.length; i++) {
         console.log(pushs[i].message);
       }
     })
    .catch(function(err){
       // エラー処理
     });
```

* プッシュ通知の更新・削除
```
// push:保存済みのプッシュインスタンス
push.set("target", ["ios"]);
push.update() // 更新
    .then(function(push){
       return push.delete(); // 削除
     })
    .then(function(){
       // 削除後処理
     })
    .catch(function(){
     });
```

* ダッシュボードからプッシュ通知を作成する
  * プッシュ通知を送信する
    * ダッシュボード左側メニューのプッシュ通知をクリックし、プッシュ通知の画面を開きます。
    * 各種項目を入力し、「プッシュ通知を作成する」ボタン押下で、プッシュ通知が作成される