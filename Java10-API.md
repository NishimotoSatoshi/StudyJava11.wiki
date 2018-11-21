Java IO
--------

詳細は、[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/api/JavaIoTest.java)を参照してください。

### Reader から Writer への移送

java.io.Reader に `transferTo​(Writer out)` というメソッドが実装されました。
これで、Reader から取得する値を、メソッド 1 つで全て Writer に移送することができるようになりました。

### Charset の指定

文字セット変換を行う時、これまで文字セット名しか指定できなかったメソッドが、
Charset オブジェクトが指定できるようにオーバーロードされました。

* java.io.ByteArrayOutputStream
    * toString​(Charset charset)
* java.io.PrintStream
    * PrintStream​(File file, Charset charset)
    * PrintStream​(OutputStream out, boolean autoFlush, Charset charset)
    * PrintStream​(String fileName, Charset charset)
* java.io.PrintWriter
    * PrintWriter​(File file, Charset charset)
    * PrintWriter​(OutputStream out, boolean autoFlush, Charset charset)
    * PrintWriter​(String fileName, Charset charset)

Collection Framework
---------------------

詳細は、[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/api/CollectionTest.java)を参照してください。

### 変更不可能な複製

これまで、コレクションをラッピングして不変オブジェクトにすることはできましたが、
スナップショットとして、コレクションを複製した上で不変オブジェクト化することができるようになりました。
ただし、要素そのものは複製されません。

* java.util.List
    * copyOf​(Collection&lt;? extends E&gt; coll)
* java.util.Set
    * copyOf​(Collection&lt;? extends E&gt; coll)
* java.util.Map
    * copyOf​(Map&lt;? extends K, ? extends V&gt; map)

Stream API
-----------

詳細は、[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/api/StreamTest.java)を参照してください。

### 不変コレクションの作成

ストリームから不変コレクションを作成するのが容易になりました。

* java.util.stream.Collectors
    * toUnmodifiableList()
    * toUnmodifiableMap​(
        Function&lt;? super T,? extends K&gt; keyMapper,
        Function&lt;? super T,? extends U&gt; valueMapper)
    * toUnmodifiableMap​(
        Function&lt;? super T,? extends K&gt; keyMapper,
        Function&lt;? super T,? extends U&gt; valueMapper,
        BinaryOperator&lt;U&gt; mergeFunction)
    * toUnmodifiableSet()
