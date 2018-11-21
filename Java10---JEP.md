Java 10 で実現した JDK 機能拡張提案 (JEP) は以下の通りです。

[286: Local-Variable Type Inference](https://openjdk.java.net/jeps/286)
------------------------------------------------------------------------

ローカル変数の宣言時に `var` を記述することで、宣言する変数の型を省略することが可能になりました。
ただし、初期値によって型が推論可能である必要があります。
詳細は、[サンプルコード](/NishimotoSatoshi/StudyJava11/blob/master/study-java11/src/test/java/jp/co/opst/nishimoto_satoshi/study_java11/java10/jep/Jep286.java) を参照してください。

[296: Consolidate the JDK Forest into a Single Repository](https://openjdk.java.net/jeps/296)
----------------------------------------------------------------------------------------------

JDK リポジトリが 1 つにまとめられたようです。
これで、複数モジュールの同期的な更新が容易になるとのことです。

[304: Garbage-Collector Interface](https://openjdk.java.net/jeps/304)
----------------------------------------------------------------------

GC インターフェースが導入されました。これにより、新しい GC の導入が容易になったようです。

[307: Parallel Full GC for G1](https://openjdk.java.net/jeps/307)
------------------------------------------------------------------

G1 GC において、フル GC が高速化のために並列化されました。

[310: Application Class-Data Sharing](https://openjdk.java.net/jeps/310)
-------------------------------------------------------------------------

ブートストラップ・クラスローダで使用されていたクラスデータ共有 (CDS) が拡張され、
カスタム・クラスローダ等でも使用可能になりました。
これにより、JVM プロセス起動の高速化、および複数の JVM プロセス起動時のフットプリント削減が見込めるようです。

[312: Thread-Local Handshakes](https://openjdk.java.net/jeps/312)
------------------------------------------------------------------

グローバル VM セーフポイントを実行せずに、スレッド上でコールバックを実行可能になったようです。
これによってスレッド操作が改善するようです。

[313: Remove the Native-Header Generation Tool (javah)](https://openjdk.java.net/jeps/313)
-------------------------------------------------------------------------------------------

javac コマンドの改善により、不要となった javah コマンドが削除されました。

[314: Additional Unicode Language-Tag Extensions](https://openjdk.java.net/jeps/314)
-------------------------------------------------------------------------------------

[BCP47](http://www.rfc-editor.org/rfc/bcp/bcp47.txt) の実装です。
以下の Unicode 言語タグがサポートされました。

* cu : 通貨タイプ
* fw : 週の開始
* rg : リージョン・オーバーライド
* tz : タイムゾーン

[316: Heap Allocation on Alternative Memory Devices](https://openjdk.java.net/jeps/316)
----------------------------------------------------------------------------------------

Java オブジェクト・ヒープを、代替メモリ・デバイスに割り当てられるようになりました。
低価格・大容量の代替メモリをオブジェクト・ヒープに使用することで、
大量のオブジェクトを高速に扱うことが可能になります。

[317: Experimental Java-Based JIT Compiler](https://openjdk.java.net/jeps/317)
-------------------------------------------------------------------------------

Java ベース JIT コンパイラ Graal を、
Linux/x64 プラットフォームで実験的に JIT コンパイラとして使用できるようになりました。

[319: Root Certificates](https://openjdk.java.net/jeps/319)
------------------------------------------------------------

JDK でルート認証局 (CA) 証明書のデフォルトセットが提供されるようになりました。

[322: Time-Based Release Versioning](https://openjdk.java.net/jeps/322)
------------------------------------------------------------------------

Java のバージョンアップがタイムベースになりました。
またそれによりバージョン番号のルールが変わりました。
