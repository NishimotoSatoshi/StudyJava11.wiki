Java Lang
----------

### 文字列の繰り返しを作成

文字列を指定回数繰り返すメソッドが追加されました。

* java.lang.String
    * repeat​(int count)

### トリミングを拡大

`Character.isWhitespace()` に該当する全てのホワイトスペース文字をトリミング対象とするメソッドが追加されました。

* java.lang.String
    * strip()
    * stripLeading()
    * stripTrailing()

### 文字列がホワイトスペース文字のみで構成されていることを判定

文字列がホワイトスペース文字のみで構成されていることを判定するメソッドが追加されました。

* java.lang.String
    * isBlank()

### 文字列を改行文字で分割したストリームを作成

文字列を `\r`、`\n`、`\r\n` で分割した文字列ストリームを作成するメソッドが追加されました。
複数行テキストを処理する時に便利です。

* java.lang.String
    * lines()

### コードポイントを文字列に変換

整数のコードポイントを文字列に変換するメソッドが追加されました。
サロゲートペアが容易に扱えるほか、一々 `char` にキャストしなくて済むのもありがたいです。

* java.lang.Character
    * toString(int codePoint)

Java IO & NIO
--------------

### パスの生成メソッドがパス自身に実装

Path クラス自身にインスタンス生成メソッドが実装されました。
パスを生成する時は、これを使うのが一番分かりやすいと思います。

* java.nio.file.Path
    * of​(String first, String... more)
    * of​(URI uri)

### 文字列の読み書きを簡易化

Files クラスに、ファイルへの文字列読み込み・書き込みを簡単に行えるメソッドが追加されました。

* java.nio.file.Files
    * readString​(Path path)
    * readString​(Path path, Charset cs)
    * writeString​(Path path, CharSequence csq, Charset cs, OpenOption... options)
    * writeString​(Path path, CharSequence csq, OpenOption... options)

### 読み書き時の文字セット変換の容易化

読み書き時に文字セット変換を行うのが容易になりました。

* java.io.FileReader
    * FileReader​(File file, Charset charset)
    * FileReader​(String fileName, Charset charset)
* java.io.FileWriter
    * FileWriter​(File file, Charset charset)
    * FileWriter​(File file, Charset charset, boolean append)
    * FileWriter​(String fileName, Charset charset)
    * FileWriter​(String fileName, Charset charset, boolean append)

### バイト配列の書き込みの容易化

オフセットと長さを指定することなく、
単にバイト配列を引き渡すだけで、バイト配列の書き込みができるメソッドが追加されました。

* java.io.ByteArrayOutputStream
    * writeBytes​(byte[] b)

### バイト配列の読み込みの容易化

バッファとなるバイト配列を生成することなく、
単に長さを指定するだけで、バイト配列の読み込みができるメソッドが追加されました。
なお、繰り返し読み込む場合は、メソッド内部で行われるバイト配列の生成がオーバーヘッドになってしまうため、
本メソッドは使用しないほうがいいと思われます。

* java.io.InputStream
    * readNBytes​(int len)

### 入出力のモックを提供

何も入力しない、何も出力しない、入出力のモックを提供するメソッドが追加されました。

* java.io.InputStream
    * nullInputStream()
* java.io.OutputStream
    * nullOutputStream()
* java.io.Reader
    * nullReader()
* java.io.Writer
    * nullWriter()

Collection Framework
---------------------

### 配列変換メソッドがきれいに

今までの配列変換メソッドは引数に配列のインスタンスを指定してましたが、
引数に配列コンストラクタ参照を指定できるメソッドが追加されました。
これで「マジックナンバー 0」が消えて、少しコードがきれいにみえる気がします。

// と言いますか、なんで `toArray​(IntFunction<T[]> generator)` の実装、<br>
// `return toArray(generator.apply(size()));` じゃないんでしょうね……。<br>

* java.util.Collection
    * toArray​(IntFunction<T[]> generator)

Optional
---------

### 値が存在しないことを判定

値が存在しないことを判定するメソッドが追加されました。

* java.util.Optional
    * isEmpty()
* java.util.OptionalInt
    * isEmpty()
* java.util.OptionalLong
    * isEmpty()
* java.util.OptionalDouble
    * isEmpty()

Functional Interface
---------------------

### Predicate の結果を逆転させる関数（述語）を提供

Predicate の結果を逆転させる関数（述語）を提供するメソッドが追加されました。
boolean を返すメソッド参照の結果を逆転させるのが楽になります。

* java.util.function.Predicate
    * not​(Predicate<? super T> target)

Regular Expression
-------------------

### 完全一致であることを判定する関数（述語）を提供

パターンに完全位置することを判定する関数（述語）を提供するメソッドが追加されました。
Stream::filterなどで正規表現を利用するのがより簡単になったと思います。

* java.util.regex.Pattern
    * asMatchPredicate()
