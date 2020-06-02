# Big JSON Arrayの読込み
大量の配列要素をConsumer&lt;T>として実行するのは以下を準備して、
- 配列のPATH
- 配列要素をJavaオブジェクトにする為のGson を生成するGsonBuilder
- JsonReader

**JsonArrayParseBuilderの生成（GsonBuilderと対象クラス指定） ⇒ PATHの指定**
**⇒ JsonArrayParseをビルド、⇒ JsonReader で解析実行**
**⇒ Consumer&lt;T> 実行**

という流れに従う。

## 使用例、
JSON
```json
{
  "group":{
    "title": "alpha",
    "itemlist":[
       {
          "name": "A",
          "flag": true,
          "time": "2020/06/05 22:14:25"
       },
      //  大量に、要素が並んでいる。。。
       {
          "name": "xxxx",
          "flag": true,
          "time": "2020/06/04 08:54:09"
       }
    ]
  }
}
```
Item.class として読み取る。JsonReader reader は生成されている。
```java
JsonArrayParseBuilder.<Item>of(new GsonBuilder().serializeNulls()
 .registerTypeAdapter(LocalDateTime.class, LocalDateTimeAdapter.of("yyyy/MM/dd HH:mm:ss"))
, TypeToken.get(Item.class).getType())
.path("group", "itemlist")
.create()
.execute(reader, t->{
	　// t = Item
});
```
この**TypeToken.get(Item.class).getType()** は、
**com.google.gson.reflect.TypeToken**　である。
JsonArrayParseBuilder#of メソッドは、Type の代わりに Class&lt;T>を渡しても良い。
