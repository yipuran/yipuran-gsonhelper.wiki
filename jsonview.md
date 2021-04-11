# JSONキー＆値の取得操作
## org.yipuran.gsonhelper.util.JsonView
JSON を読込、JSONキー："." で区切った（連結した）キーと、キーが位置するJSON値の
BiConsumer実行または、**Entry のStream** を生成する。

- JsonView インスタンスのメソッドで各機能を実行する
- 読み込んだJSON値 java.lang.Object は以下の型か、**null**　が格納される

| 読込結果として格納される型||
|:--|:--|
|String|
|Boolean|
|Integer|
|Long| Integer.MAX_VALUE より大きい場合 |
|Double| **<span style="Color:#cc0000">小数点の書式で記述されていた場合</span>** |


#### public void read(String jsontxt, BiConsumer<String, Object> biconsumer)
- BiConsumer は、JSONキー(String)と、キーが位置するJSON値(java.lang.Object)
#### public void read(Reader reader, BiConsumer<String, Object> biconsumer)
- JSON テキストを読込める java.io.Readerで BiConsumer 実行
#### public void read(InputStream in, BiConsumer<String, Object> biconsumer)
- JSON テキストを読込 InputStream → BiConsumer 実行

## Predicate検証 つき、
- JSONキー を Predicateで検証して成功なら BiConsumer実行する
#### public void read(String jsontxt, Predicate<String> predicate, BiConsumer<String, Object> biconsumer)
#### public void read(Reader reader, Predicate<String> predicate, BiConsumer<String, Object> biconsumer)
#### public void read(InputStream in, Predicate<String> predicate, BiConsumer<String, Object> biconsumer)

## Stream生成
- JSONキー(String)と、キーが位置するJSON値(java.lang.Object)のEntry のStreamを生成
#### public Stream<Entry<String, Object>> stream(String jsontxt)
#### public Stream<Entry<String, Object>> stream(Reader reader)
public Stream<Entry<String, Object>> stream(InputStream in)
