# <database>セクション #
DB接続を定義します。<br>
子要素:<connection><br>
関連:[wiki:DBコネクションプール]
||属性||意味||デフォルト||説明||
||statistics||SQL統計情報をとるか||false||SQL統計情報を取得するようにすると、各SQL実行の時間を計測しクラス・メソッド・行数などの情報と共に表示させる事が出来ます。ボトルネックとなっているSQLと特定するのに役立ちます。||
### <connection> ###
親要素:<database><br>
子要素:<param><br>
||属性||意味||デフォルト||説明||
||name||コネクション名||default||DBへの接続を取得する際に使用する名前です。name属性の異なるconnectionを複数記述することで、簡単に複数のDBへの接続を管理することができます。||
設定例
{{{
#!xml
<lacoder>
  <database>
    <connection name#"default">..</connection>
    <connection name#"second">..</connection>
  </database>
</lacoder>
}}}
{{{
#!java
Connection con # DBManager.getConnection(); // default接続
Connection con2 # DBManager.getConnection("second"); // second接続

}}}


----
# <encoding>セクション #
webエンコーディングを指定します。<br>
子要素:値<br>
関連:[wiki:MVCコントローラー]
||デフォルト||説明||
||UTF-8||webでPOST/GETしたときのエンコーディングを指定します。GETの時もここで指定した文字コードを使用するのでtomcat5以降で必要となったUseBodyEncodingURIの指定は必要ありません。||

----
# <presentation>セクション #
MVCコントローラーの設定情報を指定します。<br>
子要素:<base-path><exception-handler><filter><br>
関連:[wiki:MVCコントローラー]
### <base-path> ###
親要素:<presentation><br>
||デフォルト||説明||
||||presentation層の基点となるパッケージを記述します。指定しない場合は"http://server/com/lavans/project/presentation/member/Home.do"のようにFQDNでActionへのpathを指定する必要がありますが、この指定によって短縮できます。||

### <exception-handler> ###
親要素:<presentation><br>
||デフォルト||説明||
||||actionでエラーが起きたときに呼び出される例外ハンドラを指定します。指定が無い場合は500エラー画面が表示されます。||

### <filter> ###
親要素:<presentation><br>
||デフォルト||説明||
||||Actionを実行する前後に処理を挟むFilterクラスを指定します。複数指定可能です。Servlet API標準のFilterによるチェイン方式と違い、複数列挙しても!StackTraceが長くなることはありません。||

----
# <pager>セクション #
ページャーに関する設定を行います。<br>
子要素:<rows><rows-select><br>
関連:[wiki:MVCコントローラー]

### <rows> ###
親要素:<pager><br>
||デフォルト||説明||
||50||Pagerの１ページあたりのデフォルト行数を指定します。検索画面でpager.rowsを指定することで任意の行数に変更することができます。||

### <rows-select> ###
親要素:<pager><br>
||デフォルト||説明||
||50,100,200||Pagerの１ページあたりの行数選択selectに表示する候補の一覧です。※日本語ムツカシイね||
