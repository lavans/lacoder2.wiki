# <fqdn>セクション #
<table>
<tr>
<th>必須</th>
<th>デフォルト</th>
<th>説明</th>
</tr>
<tr>
<td>○</td>
<td> </td>
<td>パッケージ名のうち、組織を特定するFQDN部分を記述します。株式会社ラバンスの場合は"com.lavans"です。</td>
</tr>
</table>

# <project>セクション #
プロジェクト名です。
<table>
<tr>
<th>必須</th>
<th>デフォルト</th>
<th>説明</th>
</tr>
<tr>
<td>○</td>
<td> </td>
<td>パッケージ名のうち、組織のFQDNの次にくる部分です。リレープロジェクトでは"relay"と記述します。パッケージ名は<fqdn>と合わせて"com.lavans.relay"となります。</td>

# <database-dialect>セクション #
<table>
<tr>
<th>必須</th>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>○</td>
<td> </td>
<td>RDBMSの種類を記述します。現在は下記に対応しています。<br>・oracle<br>・postges<br>・h2<br>対応予定：MySQL,DB2,SQLServer<br></td>

----

# <entity-default> セクション #
エンティティ定義のデフォルトの動作を指定します。ここで定義するのはデフォルトの動作だけで、<entity>定義で個別に上書き可能です。<br>
子要素:<skip-confirm><skip-result><backup><br>

### <skip-confirm> ###
親要素:<entity-default><br>
<table>
<tr>
<th>必須</th>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>-</td>
<td> false </td>
<td>登録・更新時に確認画面を表示するかどうかを指定します。<br>true:スキップします。<br>false:スキップせずに表示します。<br>自動生成するAction,jspに影響があります。</td>

### <skip-result> ###
親要素:<entity-default><br>
<table>
<tr>
<th>必須</th>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>-</td>
<td> false </td>
<td>登録・更新完了時に完了画面を表示するかどうかを指定します。表示しない場合は一覧画面に飛びます。<br>true:スキップして一覧画面を表示します。<br>false:スキップせずに完了画面を表示します。<br>自動生成するAction,jspに影響があります。</td>

### <backup> ###
親要素:<entity-default><br>
<table>
<tr>
<th>必須</th>
<th>デフォルト</th>
<th>説明</th>
<tr>
<td>-</td>
<td> false </td>
<td>削除時に物理削除せずバックアップテーブルに移動するかどうかを指定します。<br>true:ENTITY_BAKテーブルに移動します。。<br>false:物理削除します。<br>自動生成するAction,Entity,EntityBase,Manager,Serviceに影響があります。</td>

