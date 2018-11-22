Java Lang
----------

詳細は、[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java11/api/LangTest.java)を参照してください。

文字列の繰り返しを作成
---------------------

文字列を指定回数繰り返すメソッドが追加されました。

* java.lang.String
    * repeat​(int count)

トリミングを拡大
----------------

`Character.isWhitespace()` に該当する全てのホワイトスペース文字をトリミング対象とするメソッドが追加されました。

* java.lang.String
    * strip()
    * stripLeading()
    * stripTrailing()
