* burpsuite_community_v1.7.28.jar をダブルクリックして起動します。
* 「Temporary project」を選択してNextクリック
* 「Use Burp defaults」を選択してStart Burpクリック
* ProxyタブのOptions子タブをクリック
* Proxy Listenersの 127.0.0.1:8080 行を選択してEditクリック
* Bind to address を All interfaces に変更し OK クリック→Yesクリック
* Intercept Server Responses の「Intercept responses based on the folloing rules」のチェックボックスをオン
* ブラウザのプロキシを localhost 8080 に変更する
* 以降ブラウザの操作のreqest/responseの度にProxyタブのInterceptタブがアクティブになる
* responseの値を変更することも可能だよ。
