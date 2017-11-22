# 問題
'guest'ユーザは、lessonPlans / enディレクトリ内のすべてのファイルにアクセスできます。アクセス制御メカニズムを解除し、リストされたディレクトリにないリソースにアクセスしてください。表示するファイルを選択すると、WebGoatはファイルへのアクセスが許可されたかどうかを報告します。試して取得する興味深いファイルは、WEB-INF/spring-security.xmlのようなファイルかもしれません。ファイルパスは、WebGoatの起動方法によって異なります。

Current Directory is: /.extract/webapps/WebGoat/plugin_extracted/plugin/ClientSideFiltering/lessonPlans/en

# 解決方法
このレッスンは、BurpSuiteでファイル名を傍受し、../../../../../WEB-INF/spring-security.xmlに置き換えることで解決できます。

