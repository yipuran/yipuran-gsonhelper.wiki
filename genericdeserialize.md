# 汎用デシリアライズ GenericDeserializer

リスト、単一の変数宣言に関係なく Supplier指定によるデシリアライズ

## GenericDeserializer&lt;T&gt;
GsonBuilder の registerTypeAdapter で、Supplier&lt;T&gt;とJsonDeserializeFunction&lt;S, T, C&gt;を指定する。
## JsonDeserializeFunction&lt;S, T, C&gt;
JSON読込みが実行されて**総称型 S = Stream&lt;Entry&lt;String, JsonElement&gt;&gt;**
を処理することで、GenericDeserializerで同時に指定する Supplier&lt;T&gt;からの**T**を
受け取り、同じ型 **T** を返す。<br>
必要に応じて、**総称型 C = JsonDeserializationContext **の deserialize メソッドで他のデシリアライズ定義でデシリアライズを実行する。

## 使用例
```javascript
{
  foo: { name:"X", date: "2019/03/12" },
  alist: [ { name:"A", date: "2019/03/06" },
           { name:"B", date: "2019/03/07" },
           { name:"C", date: "2019/03/08" }
         ]
}
```
Foo.class
```java
import java.time.LocalDate;

public class Foo{
   public String name;
   public LocalDate date;
   public Foo(){}
   public void setName(String name){
      this.name = name;
   }
   public void setDate(LocalDate date){
      this.date = date;
   }
}
```
Fdata.class
```java
import java.util.List;

public class Fdata{
   public Foo foo;
   public List<Foo> alist;
}
```
GenericDeserializer 指定
```java
Gson gson = new GsonBuilder().serializeNulls()
.registerTypeAdapter(new TypeToken<LocalDate>(){}.getType(),
       LocalDateAdapter.create(()->DateTimeFormatter.ofPattern("yyyy/MM/dd")))
.registerTypeAdapter(new TypeToken<Foo>(){}.getType(),
 new GenericDeserializer<Foo>(()->new Foo(), (s, t, c)->{
   s.forEach(e->{
      if (e.getKey().equals("name")) t.setName(e.getValue().getAsString());
      if (e.getKey().equals("date"))
         t.setDate(c.deserialize(e.getValue(), new TypeToken<LocalDate>(){}.getType()));
   });
   return t;
}))
.create();

Fdata data = gson.fromJson(str, new TypeToken<Fdata>(){}.getType());
```
