# <database>セクション #
DB接続を定義します。<br>
子要素:<connection><br>
関連:[wiki:DBコネクションプール]
<table>
<tr>
<th>属性</th>
<th>意味</th>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>statistics</td>
<td>SQL統計情報をとるか</td>
<td>false</td>
<td>SQL統計情報を取得するようにすると、各SQL実行の時間を計測しクラス・メソッド・行数などの情報と共に表示させる事が出来ます。ボトルネックとなっているSQLと特定するのに役立ちます。</td>
</table>

### <connection> ###
親要素:&lt;database&gt;<br>
子要素:&lt;param&gt;<br>
<table>
<tr>
<th>属性</th>
<th>意味</th>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>name</td>
<td>コネクション名</td>
<td>default||DBへの接続を取得する際に使用する名前です。name属性の異なるconnectionを複数記述することで、簡単に複数のDBへの接続を管理することができます。</td>
設定例
<pre>
 <code =class"xml">
    &lt;lacoder&gt;
      &lt;database&gt;
        &lt;connection name#"default"&gt;..&lt;/connection&gt;
        &lt;connection name#"second"&gt;..&lt;/connection&gt;
      &lt;/database&gt;
    &lt;/lacoder&gt;
 </code>
</pre>
<pre>
 <code class="java">

    Connection con # DBManager.getConnection(); // default接続
    Connection con2 # DBManager.getConnection("second"); // second接続

 </code>
</pre>


----
# <encoding>セクション #
webエンコーディングを指定します。<br>
子要素:値<br>
関連:[wiki:MVCコントローラー]
<table>
<tr>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>UTF-8</td>
<td>webでPOST/GETしたときのエンコーディングを指定します。GETの時もここで指定した文字コードを使用するのでtomcat5以降で必要となったUseBodyEncodingURIの指定は必要ありません。</td>
</table>

----
# <presentation>セクション #
MVCコントローラーの設定情報を指定します。<br>
子要素:<base-path><exception-handler><filter><br>
関連:[wiki:MVCコントローラー]
### <base-path> ###
親要素:<presentation><br>
<table>
<tr>
<th>デフォルト
<th>説明</td>
<tr>
<td>　</td>
<td>presentation層の基点となるパッケージを記述します。指定しない場合は"http://server/com/lavans/project/presentation/member/Home.do"のようにFQDNでActionへのpathを指定する必要がありますが、この指定によって短縮できます。</td>
</table>

### <exception-handler> ###
親要素:<presentation><br>
<table>
<tr>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>　</td>
<td>actionでエラーが起きたときに呼び出される例外ハンドラを指定します。指定が無い場合は500エラー画面が表示されます。</td>
</table>

### <filter> ###
親要素:&lt;presentation&gt;<br>
<table>
<tr>
<th>デフォルト<th>説明</th>
<tr>
<td>　</td>
<td>Actionを実行する前後に処理を挟むFilterクラスを指定します。複数指定可能です。Servlet API標準のFilterによるチェイン方式と違い、複数列挙しても!StackTraceが長くなることはありません。</td>
</table>

----
# <pager>セクション #
ページャーに関する設定を行います。<br>
子要素:&lt;rows&gt;&lt;rows-select&gt;<br>
関連:[wiki:MVCコントローラー]

### <rows> ###
親要素:&lt;pager&gt;<br>
<table>
<tr>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>　</td>
<td>50||Pagerの１ページあたりのデフォルト行数を指定します。検索画面でpager.rowsを指定することで任意の行数に変更することができます。</td>

### <rows-select> ###
親要素:&lt;pager&gt;<br>
<table>
<tr>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>50,100,200</td>
<td>Pagerの１ページあたりの行数選択selectに表示する候補の一覧です。※日本語ムツカシイね</td>
