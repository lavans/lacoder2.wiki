基本的に記述不要。クラスを入れ替えたいときだけ記述すればよい。<br>

<pre>
<code class="java">

    import com.lavans.luz2.util.BeanManager; // DIコンテナ
    import com.lavans.ordersystem.Order; // 注文クラス
    ...
    Order order = BeanManager.getBean(Order.class);
    // または
    // Order order = BeanManager.getBean(Order.class.toString());

</class>
</pre>
設定に何もない場合、自動的に渡したクラスのFQDN、この場合はcom.lavans.ordersystem.Orderでクラスローダーから検索し、インスタンスを作成する。

----

・もしもインスタンス化するクラスを変更したくなった場合はlacoder.xmlに元のクラスのFQDNと差し替えるクラスの対応を書きます。
<pre>
<code class="xml">

    &lt;bean id="com.lavans.ordersystem.Order" class="com.lavans.ordersystem.SecondOrder" /&gt;

</class>
</pre>
と記述すると
<pre>
<code class="java">

    Order order = BeanManager.getBean(Order.class);

</class>
</pre>
で取得するインスタンスがSecondOrderになります。


----
・クラス差し替えの為の設定
<pre>
<code class="xml">
    &lt;di&gt;
      &lt;bean id="" class=""/&gt;
    &lt;/di&gt;
</class>
</pre>
----
・JUnitでテスト毎にクラスを入れ替える
<pre>
<code class="java">

    BeanManager.load("test/com/lavans/ordersystem/service/ServiceTest.xml");

</class>
</pre>
と記述すれば、本番用の設定ファイル(lacoder.xml)を読み込んだ上に、単体テスト用の変更点だけ書き換えることができます。
例)テストソース(!ServiceTest.java)と同じディレクトリに設定ファイル(!ServiceTest.xml)を置いた場合、
<pre>
<code class="java">

	@Before
	public void setUp() throws Exception {
		BeanManager.load(this.getClass().getName().replace(".", "/")+".xml");
	}

</class>
</pre>
生成するインスタンスのスコープがSingletonの場合は、設定ファイルを用意せずに入れ替えることが可能です。
<pre>
<code class="java">

    BeanManager.setSingletonInstance(Service.class, new Service(){
    	@Override
    	public void method() throws Exception {
		throw new Exception("test");
	}
});

</class>
</pre>
このように無名クラスを使ってService#method()が常に例外を生成するように指定することが出来ます。

----
・アノテーションでのインジェクション指定はどこで宣言されてるか探すのが大変。[[br]]
・システムのスピンアップ時にクラス検索してアノテーションチェックするのは起動コストかかる。[[br]]


