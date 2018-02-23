###  開発作業の流れ（プロジェクト作成からアプリ配布まで）

* Cordovaのプロジェクトを作成
* 作成したプロジェクト内でAngularのプロジェクトを作成
  * CordovaのプロジェクトとAngularのプロジェクトをマージする
  * package.jsonなど上書きしてしまうが、とりあえずそのままng new
* angular-cliでビルド
  * ビルド資産の出力先はwwwディレクトリ
* GitHubにPush（wwwも含める）
* werckerがフック
  * build,testなど
  * 必要なファイルをmonacaに合わせたフォルダ構成にする
  * GitHubのdeployブランチにPush
* monacaCIがフック
  * iOS, Android用のbuild
  * ビルド済みファイルをDeployGateへ送る
* DeployGateでアプリ配布
