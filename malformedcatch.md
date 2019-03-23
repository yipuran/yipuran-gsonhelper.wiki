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
JsonMalformed check = JsonMalformed.of((l, c, p)->{
    System.out.println("line   = " + l );
    System.out.println("column = " + c );
    System.out.println("path   = " + p );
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
