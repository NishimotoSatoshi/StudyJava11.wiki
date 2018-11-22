Java 11 で実現した JDK 機能拡張提案 (JEP) は以下の通りです。

[181: Nest-Based Access Control](https://openjdk.java.net/jeps/181)
--------------------------------------------------------------------

内部クラスから、その定義クラス（外部クラス）の private メソッドを呼び出す時の仕様が変更されています。
なお、プログラミング記述上の変化はありません。

[309: Dynamic Class-File Constants](https://openjdk.java.net/jeps/309)
-----------------------------------------------------------------------

Constant Dynamic (condy) と呼ばれる機能です。
コンパイル時にはまだ確定していない値を、Constant Pool に格納できます。
ただし Java 11 では、システムプロパティの値を変更しないと使用できません。

[315: Improve Aarch64 Intrinsics](https://openjdk.java.net/jeps/315)
---------------------------------------------------------------------

Aarch64 に関して、三角関数の改善を行ったようです。

[318: Epsilon: A No-Op Garbage Collector](https://openjdk.java.net/jeps/318)
-----------------------------------------------------------------------------

イプシロン GC という、何もしない GC が実装されました。
性能試験などで CG を計測範囲に入れたくない時や、
実行後に JVM を終了するクライアントやサーバーレスなどで利用できるかもしれません。

[320: Remove the Java EE and CORBA Modules](https://openjdk.java.net/jeps/320)
-------------------------------------------------------------------------------

以下のモジュールが削除されました。
削除されたモジュールは、今後、JakartaEE に移管されるようです。

* java.xml.ws
* java.xml.bind
* java.activation
* java.xml.ws.annotation
* java.corba
* java.transaction
* java.se.ee
* jdk.xml.ws
* jdk.xml.bind

[321: HTTP Client (Standard)](https://openjdk.java.net/jeps/321)
-----------------------------------------------------------------

HTTP Client API が正式に実装されました。
[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java11/jep/Jep321.java)を参照してください。

[323: Local-Variable Syntax for Lambda Parameters](https://openjdk.java.net/jeps/323)
--------------------------------------------------------------------------------------

ラムダ式の引数に `var` が使用できるようになりました。
特にプログラミング上の利点はないようにみえますが、`var` を記述するとアノテーションが記述できるようです。
[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java11/jep/Jep323.java)を参照してください。

[324: Key Agreement with Curve25519 and Curve448](https://openjdk.java.net/jeps/324)
-------------------------------------------------------------------------------------

[RFC7748](https://tools.ietf.org/html/rfc7748) の実装です。
既存の Diffie-Hellman 方式よりも効果的で安全な鍵交換方式だそうです。

[327: Unicode 10](https://openjdk.java.net/jeps/327)
-----------------------------------------------------

Unicode 10.0 に対応しました。

[328: Flight Recorder](https://openjdk.java.net/jeps/328)
----------------------------------------------------------

Java Flight Recorder は、アプリケーションや JVM から各種情報を収集します。
Java Mission Control (JMC) を利用する際に使用されます。

[329: ChaCha20 and Poly1305 Cryptographic Algorithms](https://openjdk.java.net/jeps/329)
-----------------------------------------------------------------------------------------

[RFC7539](https://tools.ietf.org/html/rfc7539) の実装です。
TLS の暗号方式である ChaCha20-Poly1305 が実装されました。

[330: Launch Single-File Source-Code Programs](https://openjdk.java.net/jeps/330)
----------------------------------------------------------------------------------

1 つの Java ファイルで依存関係が完結していて、かつ main メソッドが実装されている場合、
その Java ファイルを Java コマンドで実行できるようになりました。
なお、クラスパスに指定されたクラスへの依存は大丈夫のようです。
[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java11/jep/Jep330.java)を参照してください。

[331: Low-Overhead Heap Profiling](https://openjdk.java.net/jeps/331)
----------------------------------------------------------------------

ヒープ割り当て状況の情報収集に関する機能のようです。
実際に利用する時は、Java Flight Recorder を使用することになると思われます。

[332: Transport Layer Security (TLS) 1.3](https://openjdk.java.net/jeps/332)
-----------------------------------------------------------------------------

[RFC8446](https://tools.ietf.org/html/rfc8446) の実装です。
TLS 1.3 がサポートされました。

[333: ZGC: A Scalable Low-Latency Garbage Collector (Experimental)](https://openjdk.java.net/jeps/333)
-------------------------------------------------------------------------------------------------------

ZGC という、低遅延の GC が試験的に実装されました。
非常に大きいサイズのヒープを処理でき、停止時間は 10 ミリ秒以内ということです。

[335: Deprecate the Nashorn JavaScript Engine](https://openjdk.java.net/jeps/335)
----------------------------------------------------------------------------------

JavaScript エンジンである Nashorn が非推奨になりました。
代替として、[GraalJS](https://github.com/graalvm/graaljs) の利用が提案されています。

[336: Deprecate the Pack200 Tools and API](https://openjdk.java.net/jeps/336)
------------------------------------------------------------------------------

圧縮スキーマのひとつである Pack200 の API が非推奨になりました。
