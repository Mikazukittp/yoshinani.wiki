## 基本方針
* third partyのシステムとの通信、tokenの取得はネイティブ側で行う。
* サーバ側は取得されたtokenを保存し、そのtokenを持って認証を行う。
* なりすましを防ぐため、tokenとは別にtokenとsaltを組み合わせ、さらに（同一の暗号化方式で）暗号化したhash_keyで認証を行う。

## 補足点

### APIの仕様について

[POST] /oauth_registrations
(APIのインターフェースは https://github.com/Mikazukittp/yoshinani/wiki/API-wiki#oauthregistrations-collections 参照)

上記APIはcontrollerの中で新規登録かログインかを判別しており、その際の挙動は以下の通りです。

* 新規登録の場合
id以外nilのuserを作成（oauth経由以外は許可していない）、そのオブジェクトを返します。

* ログインの場合
合致したuserのオブジェクトを返します。

いずれの場合もI/Fは同一なので、特に意識せずネイティブ側から叩けます。

### Oauth登録経由でのuserについて

Oauth経由でのuserはid以外nilの状態で作成されます。
userのupdateメソッドで（[PATCH] /oauth_registrations）アップデートさせてやってください。
Oauth経由で、のっぺらぼうカスタマーの時に限り、updateでpasswordを入れると、createの時と同じ挙動をします。