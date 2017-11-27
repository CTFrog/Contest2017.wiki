# 問題
## Stage1
Select UserリストボックスにはないCEOのNeville Bartholomewの給与額を見つけてください。
見つけた給与額を下部のテキストボックスに入力し「Submit Answer」ボタンをクリックするとクリアです。
## Stage2
サーバ側JSPファイルを修正する問題のため、割愛します。

# 解決方法
## Stage1
1. FireFoxで操作してください。
1. Select Userリストボックスを操作してだれかの情報を表示してください。
1. 表示された行を右クリックして「要素を調査」を選択してください。
1. 表示されたHTMLの中から id="hiddenEmployeeRecords" のtableタグを探してください。
1. tableタグを展開し、複数のtrから id=112のtrタグを展開してください。
1. Neville BartholomewのSalaryを発見することができます。

