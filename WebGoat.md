* General
  * [[Http Basics|WebGoat Http Basics]]
* AJAX Security
  * [[JSON Injection|WebGoat JSON Injection]]
* Injection Flaws
  * [[String SQL Injection|WebGoat String SQL Injection]] 

# General
## Http Basics

### クリアするための操作

1. Enter your Nameのテキストボックスに自分の名前を入れます（なんでもいいです）
1. Go!をクリックします。
1. Congratulations. You have successfully completed this lesson.

### 問題文（英文）
Enter your name in the input field below and press "Go!" to submit. The server will accept the request, reverse the input and display it back to the user, illustrating the basics of handling an HTTP request. 

The user should become familiar with the features of WebGoat by manipulating the above buttons to view hints, show the HTTP request parameters, the HTTP request cookies, and the Java source code. You may also try using OWASP Zed Attack Proxy for the first time.

### 問題文（翻訳）
下の入力フィールドにあなたの名前を入力し、「Go！」を押します。提出する。サーバーは要求を受け入れ、入力を取り消してユーザーに表示し、HTTP要求の処理の基本を示します。

ヒントを表示し、HTTPリクエストパラメータ、HTTPリクエストクッキー、およびJavaソースコードを表示するために、上記のボタンを操作することによって、WebGoatの機能に慣れる必要があります。 OWASP Zed Attack Proxyを初めて使用することもできます。

# Access Control Flaws（アクセスコントロールの欠陥）
## Using an Access Control Matrix（アクセス制御マトリックスの使用）
### クリアするための操作
### 問題文（英文）
In a role-based access control scheme, a role represents a set of access permissions and privileges. A user can be assigned one or more roles. A role-based access control scheme normally consists of two parts: role permission management and role assignment. A broken role-based access control scheme might allow a user to perform accesses that are not allowed by his/her assigned roles, or somehow allow privilege escalation to an unauthorized role.
General Goal(s):

Each user is a member of a role that is allowed to access only certain resources. Your goal is to explore the access control rules that govern this site. Only the [Admin] group should have access to the 'Account Manager' resource.
### 問題文（翻訳）
ロールベースのアクセス制御スキームでは、ロールは一連のアクセス許可と特権を表します。ユーザーには、1つ以上の役割を割り当てることができます。役割ベースのアクセス制御方式は、通常、役割の権限管理と役割の割り当てという2つの部分から構成されます。ロールベースのアクセス制御スキームが壊れていると、割り当てられたロールで許可されていないアクセスを実行するか、または許可されていないロールへの権限の昇格が許可される可能性があります。

各ユーザーは、特定のリソースにのみアクセスできるロールのメンバーです。あなたの目標は、このサイトを管理するアクセス制御ルールを調べることです。 [管理者]グループのみが 'アカウントマネージャー'リソースにアクセスする必要があります。

### ヒント（英文）
Many sites attempt to restrict access to resources by role.

### ヒント（翻訳）
多くのサイトでは、役割別にリソースへのアクセスを制限しようとしています。

### Solution（解決方法）
This exercise is straightforward. You need to find a user where you can access a resource that you shouldn't be able to access.
After a few attempts you will learn that Larry can access resources of the role Account Manager.
このエクササイズは簡単です。あなたは、アクセスできないリソースにアクセスできるユーザーを見つける必要があります。
いくつかの試みの後で、Larryがアカウントマネージャの役割のリソースにアクセスできることを学びます。

# 大分類
## 小分類
### クリアするための操作
### 問題文（英文）
### 問題文（翻訳）
### ヒント（英文）
### ヒント（翻訳）