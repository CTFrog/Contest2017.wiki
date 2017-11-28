# 問題
「Activate!」ボタンを活性化させてください。

# 解決策
1. BurpSuiteを使用してHTTPレスポンスを操作する必要があります。
1. Licence Keyに値を入れるとAjax通信が開始されます。HTTPレスポンスをインターセプトしてください。
1. HTTPレスポンスを `document.form.SUBMIT.disabled = false;` に書き換えてForwardしてください。
1. 「Activate!」ボタンが活性化されています。

* `document.form.SUBMIT.disabled = false;` がどこに挿入されるのかは不明