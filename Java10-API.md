Java IO
--------

詳細は、[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/api/JavaIoTest.java)を参照してください。

### 入力から出力への移送

java.io.Reader に `transferTo​(Writer out)` というメソッドが実装されました。
これで、入力から取得する値を、メソッド 1 つで全て出力することができるようになりました。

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
