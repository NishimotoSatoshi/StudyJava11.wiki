Java IO
--------

詳細は、[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/api/JavaIoTest.java)を参照してください。

### Reader から Writer への移送

Reader から取得する値を、メソッド 1 つで全て Writer に移送することができるようになりました。

* java.io.Reader
    * transferTo​(Writer out)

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

### ストリームから不変コレクションを作成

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

Optional
---------

詳細は、[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/api/OptionalTest.java)を参照してください。

### 値が存在しない場合は例外がスローされることをメソッド名に明示

Optional に `orElseThrow()` が実装されました。
`get()` と実質的に同じ振る舞いをしますが、値が存在しない場合は例外がスローされることをメソッド名で明示しているため、
今後はこちらを使うべきという議論もあるようです。

* java.util.Optional
    * orElseThrow()
