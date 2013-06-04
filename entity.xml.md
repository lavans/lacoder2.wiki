# entity.xml #
エンティティ定義を行う設定ファイルです。通常パッケージ毎に用意し、実際のファイル名は"admin.xml"のように"<パッケージ名>.xml"となります。開発対象となるプロジェクトのconf/lacoderディレクトリ配下に配置します。

# package #
パッケージを定義します。
子要素:<entity>,<enum><br>
関連:[wiki:lacoder.xml]
||属性||意味||デフォルト||説明||
||name||名称|| ||パッケージ名のうち、プロジェクト名より後ろを記述します。プロジェクト名はlacoder.xmlで定義します。||

## entity ##
親要素:<package><br>
子要素:<attr><br>
エンティティを定義します。
||属性||意味||デフォルト||説明||
||name||名称|| ||エンティティ名をキャメルケースで記述します。SQL上ではキャメルケースが"_"区切りに変更されます。||
||title||タイトル|| ||画面上やコメントに表示されるエンティティ名です。||
||primary-key||名称|| ||プライマリキーとなる項目を記述します。カンマ区切りで複数列挙すると複合キーになります。||
||role||操作可能なロール|| ||このエンティティを操作可能なロールを記述します。"admin"と書いてあれば"presentation/admin/"の下にこのエンティティを操作するためのActionやjspが配置されます。"admin,member"とあれば前記に加えて"presentation/member/"の下にも童謡のファイルが作成されます。||

### attr ###
親要素:<entity><br>
エンティティの属性を定義します。
||属性||意味||デフォルト||説明||
||class||class型|| || クラスの型を指定します。FQDNで指定するか、"."で始めることでモデルのパスまでを省略することが出来ます。".admin.Admin"と書くと"com.lavans.relay.model.admin.Admin"に変換されます。||
||enum||enum型|| ||enumの型を指定します。getTypeEnumId()でString型の値を、getTypeEnum()メソッドでEnumのインスタンスを取得することが出来ます。||

||name||名称|| ||属性名をキャメルケースで記述します。SQL上ではキャメルケースが"_"区切りに変更されます。MemberクラスのIDを入れるときはnameを"memberId"とし、classに".member.Member"と指定しておくとMemberクラスのインスタンスへのアクセッサを自動生成時にEntityBaseに生成します。||
||type||型|| ||Javaの型を記述します。int,Integer,long,Long,double,Double,String,Date,boolean,Boolean,BigDecimal,byte[]に対応しています。(JavaType.java)||
||title||タイトル|| ||画面上やコメントに表示される属性名です。||
||format||日付フォーマット|| yyyy-MM-dd ||Date型ではフォーマット用のメソッドが!EntityBaseに自動生成されます。その際のフォーマットを指定します。個別にフォーマットを変更したい場合はEntityクラスでオーバーライドします。||
