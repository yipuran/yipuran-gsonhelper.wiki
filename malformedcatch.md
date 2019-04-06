# MalformedExceptionの捕捉
JsonParser または、fromJson実行時の例外捕捉からJSON書式エラーを確認するために、
以下のクラスと関数型インターフェースが存在する。

|class & interface||
|:-|:-|
|JsonMalformed|JSON書式エラー確認処理|
|JsonErrorConsumer|JSONエラーMalformedJsonException 解析インターフェース|
書式エラーのJSON
```
{
   "A":"123",
}
```

```java
JsonMalformed check = JsonMalformed.of((l, c, p, t)->{
    System.out.println("line   = " + l );
    System.out.println("column = " + c );
    System.out.println("path   = " + p );
    System.out.println("detail = " + t );
    // t ＝　JsonErrorType
}, u->{
    System.out.println("unknown :" + u.getMessage() + " "+u.getClass().getName());
});
try{
   JsonReader reader	 = new JsonReader(new StringReader(str));
   new JsonParser().parse(reader);
}catch(Exception e){
  if (check.confirm(e)){
      // TODO 書式エラー以外のエラー
  }
}
```
## JsonErrorType

|JsonErrorType|例外メッセージ|エラー事象|
|:-|:-|:-|
|UnterminatedObject　| Unterminated object |  value表現エラー<br>  例） "date" : 2019/12/03 <br>"date" : 201-12-03 はこのエラーにならない。 |
|UnterminatedString|Unterminated String|value表現エラー(文字列を期待されてるのに文字列認識できない） <br> 例） "a": '|
|UnterminatedArray|Unterminated array|value表現エラー(配列を期待されてるのに、配列認識できない）<br>  例） "a": ["1":12]|
|ExpectedName|Expected name|キーの表現が解釈できない（想定できない）<br>例）{} : 2<br>  : 3|
|SeparatorError|Expected ':'|JSON key-value 区切り文字が ':' でない|
|ExpectedValue|Expected value|value 表現解釈できない（想定できない）<br>例）　"data": /03|
|UnexpectedValue|Unexpected value|想定外の value<br>例）　"s2":  , |
