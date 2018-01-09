************************************************************************************************************************
# WireShark
### 解析Memo
* まずは統計情報を見る。
  * プロトコル階層(Protocol Hierarchy)でプロトコルの傾向を見る。  
    パケット内に包括されたあやしい別プロトコルは存在するか。
  * 対話(Conversations)でパケットのやりとりの傾向を見る。  
    登場人物は誰か。使用されているポートはどこか。通信数が多い/少ないポートはあるか。

### 参考URL
|URL                                                                                                |CTF|
|:------------------------------------------------------------------------------------------------------|:-:|
|[Wiresharkでの”Bad TCP”エラー](http://milestone-of-se.nesuke.com/knowhow/wireshark-tcp-error/)          |*|
|[WireSharkのフィルター](http://sugarsugar.conf.jp/wireshark%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC)|*|
|[basic認証の挙動](https://qiita.com/STomohiko/items/52c21904d1753e47315b)                               |ksnctf#8|
|[Digest認証の挙動](https://qiita.com/STomohiko/items/85fc2264c54832c11cbc)                              |ksnctf#9|
|[]()||
************************************************************************************************************************
# Forensics
### 解析Memo
* docxはzipにできる

### 参考URL
|URL                                                                                                  |CTF|
|:--------------------------------------------------------------------------------------------------------|:-:|
|[Forensics入門](https://qiita.com/knqyf263/items/6ebf06e27be7c48aab2e)            |*|
|||
|||
|||

************************************************************************************************************************
# Web
### 解析Memo
*
### 参考URL
|URL                                                                                                  |CTF|
|:--------------------------------------------------------------------------------------------------------|:-:|
|[PHPで==の代わりにstrcmp関数を使うことによる問題点](http://d.hatena.ne.jp/hnw/20090123)|ksnctf#32|
|[Unauthorized Access: Bypassing PHP strcmp()](http://danuxx.blogspot.jp/2013/03/unauthorized-access-bypassing-php-strcmp.html)|ksnctf#32|
|[PHP 5.3 でネイティブ関数の引数型エラー時の返り値が変更になったけど大丈夫？](http://co3k.org/blog/33)|ksnctf#32|
|[セキュアPerlプログラミング open 文を使ったCGI プログラム](https://www.ipa.go.jp/security/awareness/vendor/programmingv1/a04_01.html)|ksnctf#26|
|[CGI版PHPにリモートからスクリプト実行を許す脆弱性(CVE-2012-1823)](https://blog.tokumaru.org/2012/05/php-cgi-remote-scripting-cve-2012-1823.html)|ksnctf#12|
|[かたはらいたし。ksnctf #12 Hypertext Preprocessor](http://tmsk8219.hatenablog.com/entry/2016/08/22/165340)|ksnctf#12|
|[今更だけど、なんでeregがダメかっていうことを説明するよ。(PHP脆弱性)](http://www.ielove-group.jp/blog/56)||
|[]()||
|[]()||

************************************************************************************************************************
# Encrypt
### 解析Memo
*
### 参考URL
|URL                                                                                                  |CTF|
|:--------------------------------------------------------------------------------------------------------|:-:|
|[/etc/shadowについて勉強してみた](http://hitsumabushi-pc.blogspot.jp/2011/12/etcshadow.html)|ksnctf#14|
|[/etc/passwdと/etc/shadowファイルについてのまとめ](http://www.server-memo.net/centos-settings/system/passwd_shadow.html)|ksnctf#14|
|[KSNCTF #14 John](http://sekai013.hatenablog.com/entry/2015/04/02/025305)|ksnctf#14|
|[Hash Toolkit](http://hashtoolkit.com/)||
|[]()||
|[]()||

************************************************************************************************************************
# Linux
### 解析Memo
* Permission denied の時はシンボリックリンクという手もあり。
### 参考URL
|URL                                                                                                  |CTF|
|:--------------------------------------------------------------------------------------------------------|:-:|
|[シンボリックリンクの作成と削除](https://qiita.com/colorrabbit/items/2e99304bd92201261c60)|ksnctf#13|
|[ksnctf #13 Proverb](http://haneuma0628.hatenablog.jp/entry/2014/07/18/024652)|ksnctf#13|
|[]()||
|[]()||
|[]()||
|[]()||
|[]()||
************************************************************************************************************************
# Python
|Category|URLLinst|
|:------:|:-------|
|基本|[学生のためのPython講座 - 基本を知ろう](http://python4study.9isnine.com/abc)|
|基本|[Pythonらしいコードの書き方](http://kesin.hatenablog.com/entry/2013/05/12/004541)|
|基本|[Python入門 - 演算子](http://www.tohoho-web.com/python/operators.html)|
|文字列|[【Python入門】Print文での文字列の出力の仕方](http://programming-study.com/technology/python-print/)|
|文字列|[Python文字列操作](https://qiita.com/tomotaka_ito/items/594ee1396cf982ba9887)|
|文字列|[【Python】大文字・小文字・数字判定を行うメソッド](http://yy161sub.hatenablog.com/entry/2016/10/17/183741)|
|文字列|[Pythonで動的にゼロ埋めする方法](https://qiita.com/shirakiya/items/b1581b29869434d2a8ae)|
|文字コード|[訳：すべてのソフトウェアデベロッパーがUnicodeとキャラクタセットについて完全明確に知っていなければならない絶対最小限のこと（問答無用！）](https://www.supinf.co.jp/tech/2014/12/03/joel-unicode/)|
|ファイル|[Pythonでファイルを一行ずつ読み込む](https://qiita.com/ymko/items/835083617e527c14521e)|
|ファイル|[pythonでファイルをbase64エンコードする処理と、base64をデコードしてファイルに書き込む処理](http://y0m0r.hateblo.jp/entry/20140907/1410098105)|
|ファイル|[Python (バイナリファイル入出力)](http://www.not-enough.org/abe/manual/api-aa09/fileio2.html)|
|ファイル|[pythonでwithによるネストを防ぐ](http://minus9d.hatenablog.com/entry/2016/09/22/194316)|
|ファイル|[pythonでcsvファイルを整形したいが、一行間隔で空行を出力してしまいハマった話](http://helloworldryo.hatenablog.com/entry/2014/05/07/031628)|
|ファイル|[WindowsでCP932(Shift-JIS)エンコード以外のファイルを開くのに苦労した話](https://qiita.com/Yuu94/items/9ffdfcb2c26d6b33792e)|
|配列|[Pythonで辞書の要素を追加・削除をする：del(), pop(), clear()](http://uxmilk.jp/8696)|
|配列|[キーの指定と値の取得](https://www.pythonweb.jp/tutorial/dictionary/index2.html)|
|行列|[numpyの使い方](https://qiita.com/jyori112/items/a15658d1dd17c421e1e2)|
|行列|[python で等高線を描くなら meshgrid して contour](http://ailaby.com/contour/)|
|ハッシュ|[Pythonでソルト付きでハッシュ計算をする方法](https://qiita.com/komeiy/items/2fe415852e58c76ab1f7)|
|エンコード|[Pythonで日本語(utf-8)のbase64エンコード・デコードを行う](https://qiita.com/yamamotok/items/07dee14fce5fae539660)|
|画像|[初めてのPython画像処理](https://qiita.com/uosansatox/items/4fa34e1d8d95d8783536)|
|画像|[PIL/Pillow チートシート](https://qiita.com/pashango2/items/145d858eff3c505c100a)|
|画像|[Python Imaging Libraryの使い方 ～The Image Module](http://d.hatena.ne.jp/white_wheels/20100311/p2)|
|画像|[pythonで画像からQRコードを読み込む ※若干間違えているので注意](https://python-minutes.blogspot.jp/2017/06/pythonqr_28.html)|
|画像|[Python 3.5 対応画像処理ライブラリ Pillow (PIL) の使い方](https://librabuch.jp/blog/2013/05/python_pillow_pil/)|
|通信|[[Python] requestsモジュールを使って楽々HTTP(s)通信を行う](http://www.yoheim.net/blog.php?q=20170802)|
|通信|[Python Requestsモジュールについて](https://qiita.com/hththt/items/14bfc2bf23192b020371)|
|通信|[Requests の使い方 (Python Library)](https://qiita.com/sqrtxx/items/49beaa3795925e7de666)|
|パッケージ|[Pythonパッケージをオフライン環境にインストールするTIPS](http://sheeplogh.hatenablog.com/entry/2015/08/15/015521)|
|データベース|[PythonのSQLiteで検索するとIncorrect number of bindings supplied. The current statement uses 1, 10 supplied.と表示される](https://techracho.bpsinc.jp/baba/2010_07_16/2130)|
||[]()|
||[]()|
||[]()|
||[]()|
|CTF|[CTFの自分用メモ（Python関連メモ）](https://qiita.com/naari/items/8f2f5e7d42c2126b6aa2)|
||[]()|
||[]()|
||[]()|
|環境|[MacにAnacondaでPythonの開発環境を構築してみる](http://no-title.com/programming/anaconda)|
|環境|[Pythonインタプリタ内で日本語入力が使えない件](http://d.hatena.ne.jp/ameotokopg/20170114/1484395035)|
|環境|[Qiitaのストックも確認]()|
||[]()|

************************************************************************************************************************
# Others
|URLLinst|
|:-------|
|[Markdown記法一覧](https://qiita.com/oreo/items/82183bfbaac69971917f)|
|[curl コマンド 使い方メモ](https://qiita.com/yasuhiroki/items/a569d3371a66e365316f)|
|[ideone (web上でソースを実行できるサービス)](https://ideone.com/)|
|[]()|
|[]()|
|[]()|
|[]()|