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

[323: Local-Variable Syntax for Lambda Parameters](https://openjdk.java.net/jeps/323)
--------------------------------------------------------------------------------------

[324: Key Agreement with Curve25519 and Curve448](https://openjdk.java.net/jeps/324)
-------------------------------------------------------------------------------------

[327: Unicode 10](https://openjdk.java.net/jeps/327)
-----------------------------------------------------

[328: Flight Recorder](https://openjdk.java.net/jeps/328)
----------------------------------------------------------

[329: ChaCha20 and Poly1305 Cryptographic Algorithms](https://openjdk.java.net/jeps/329)
-----------------------------------------------------------------------------------------

[330: Launch Single-File Source-Code Programs](https://openjdk.java.net/jeps/330)
----------------------------------------------------------------------------------

[331: Low-Overhead Heap Profiling](https://openjdk.java.net/jeps/331)
----------------------------------------------------------------------

[332: Transport Layer Security (TLS) 1.3](https://openjdk.java.net/jeps/332)
-----------------------------------------------------------------------------

[333: ZGC: A Scalable Low-Latency Garbage Collector (Experimental)](https://openjdk.java.net/jeps/333)
-------------------------------------------------------------------------------------------------------

[335: Deprecate the Nashorn JavaScript Engine](https://openjdk.java.net/jeps/335)
----------------------------------------------------------------------------------

[336: Deprecate the Pack200 Tools and API](https://openjdk.java.net/jeps/336)
------------------------------------------------------------------------------
