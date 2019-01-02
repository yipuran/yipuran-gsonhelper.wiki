## JSONキーPATHによるJsonElement抽出

### org.yipuran.gsonhelper.JsonPathSearch

"." ドットで区切った JSON キーのパスを指定して Optional&lt;JsonElement&gt;
 を求める関数型インターフェース

JSON キーは、半角英数字と "_" アンダースコア文字だけの約束とする。
キーにマッチしない場合、Optional.empty() を取得することになる。

（使用例）
 JSON ファイル test.json の中身
     { "a":{ "b":{ "c": 2345 , "num":[0,1,2] } } }

```java
try(InputStream in = new FileInputStream("test.json");
   Reader reader = new InputStreamReader(in, "UTF-8")){
      JsonElement je = new JsonParser().parse(reader);
      JsonPathSearch js = JsonPathSearch.of(je->{
      je->je.ifPresent(e->{
         System.out.println( e.getAsInt() );
      });
   });
   js.compute("a.b.c", je);
}catch(IOException e){
   e.printStackTrace();
}
```
または、
```java
JsonPathSearch.of(je->{
   je.ifPresent(e->{
      e.getAsJsonArray().forEach(t->{
         System.out.println( t.getAsInt() );
      });
   });
}).compute("a.b.num", reader);
```
Ver4.3 より、より、追加された default の compute メソッド

   default void compute(List&lt;String&gt; keylist, JsonElement je)

   default void compute(List&lt;String&gt; keylist, Reader reader)

   default void compute(List&lt;String&gt; keylist, String jsonstring)

を使用するなら、
```java
JsonPathSearch.of(je->{
   je.ifPresent(e->{
      e.getAsJsonArray().forEach(t->{
         System.out.println( t.getAsInt() );
      });
   });
}).compute(Arrays.asList("a", "b", "num"), reader);
```
