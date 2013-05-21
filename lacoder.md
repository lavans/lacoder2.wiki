[[PageOutline]]
= lacoderとは =
「lavans coder」の略です。Java開発を楽にするための共通クラス群＋コードジェネレーターです。
主な機能は下記です。
 * xmlファイルの読み込み(utils.Config)
 * JDBCコネクションプール機能(sqlパッケージ)
 * 超シンプルなMVCコントローラー(controllerパッケージ)
 * 設定不要のDI(diパッケージ)
 * 分散オブジェクト(remoteパッケージ)
 * Webアプリ自動生成(lacoder-generator)

== News 更新情報 ==
 * 2011/04/28 luz2->lacoder名称統合
 * 2011/02/08 Wiki着手

== ドキュメント ==
 * [wiki:ポリシー]
 * [wiki:アーキテクチャ概要]
 * [wiki:動かしてみよう]
 * [wiki:アーキテクチャ詳細](optional)
 * [wiki:フォルダ構成]
 * [wiki:XMLReader]
 * [wiki:DBManager]
 * [wiki:DIContainer]
 * [wiki:RemoteProcedureCall]
 * [wiki:拡張子について]
 * [wiki:jspテンプレート]
 * [wiki:用語集]
 * [wiki:TODO]

=== 設定ファイルリファレンス ===
 * [wiki:lacoder.xml]
 * [wiki:lacoder-generator.xml]
 * [wiki:entity.xml]
 * [wiki:dao.xml]
=== tagfileリファレンス ===
 * [wiki:checkbox.tag]
 * [wiki:errors.tag]
 * [wiki:pager.tag]
 * [wiki:paramstring.tag]
 * [wiki:radio.tag]
 * [wiki:select.tag]
 * [wiki:selectArray.tag]
 * [wiki:utils.tag]

== メンバー ==
プロジェクトメンバーに関する情報を記述します。
||名前||役割||
||dobashi||リーダ||

== 略歴 ==
||2000年?||ConnectionPool, Logger, Xmlファイル読み込みを[http://lavans.jp/soft/lavansutil lavansutil]として作成。[http://sourceforge.jp/projects/lavansutil/ sourceforge.jp]に公開。  
||2002年?||中小企業診断システムにてORMコード、enumクラス、jspファイルを自動生成するlamen作成開始。  
||2005年||S社証券取引システムにてlamen2作成。ブラウザから1クリックで各種ファイルを生成できるように機能拡張。  
||2006年||Loggerを削りWeb系の共通機能を足してluzに名前変更し、社内限定で利用開始。  
||2007年||コミュニティサイトシステムにてlamen3作成。  
||2007年||FXシステムにてfxmobile_lamen。SQL xmlファイル外出しなど。  
||2008年||luzのうちあまり汎用的でない機能をそぎ落としてluz2としてJSOXシステムから適用開始。  
||2008年||JSOXシステムにてcilne_lamen。自動生成や上書き対応など。  
||2008年||シンプルなRemoteProcedureCallシステムのlremoteを作成。[http://sourceforge.net/projects/lremote/ sourceforge.net]で公開。  
||2009年||lamenをlacoderに改名。struts2対応してController系の自動生成を大幅変更。自動生成や上書き対応など。  
||2010年||ログ監視システムSoberを作成。シンプルなMVC Controllerシステムを作成。サーバー=クライアント通信にlremoteを使用。  
||2011年||SoberのController,lremoteをluz2に統合。

== SVNリポジトリ ==
svn://lakshmi/home/svn/lavans/trunk/luz2

この Wiki ページの完全なリストは、 TitleIndex をご覧下さい。