## GenericMapDeserializer の使用方法
```java
Gson gson = new GsonBuilder()
.registerTypeAdapter(new TypeToken<Map<String, Object>>(){}.getType()
                     , new GenericMapDeserializer())
.serializeNulls().create();
Map<String, Object> map
 = gson.fromJson(string, new TypeToken<Map<String, Object>>(){}.getType());
```
## LocalDate Adapter
```java
Gson gson = new GsonBuilder()
.registerTypeAdapter(LocalDate.class, LocalDateAdapter.create(()->DateTimeFormatter.ofPattern("yyyy/MM/dd")))
.create();
```
## LocalDateTime Adapter
```java
Gson gson = new GsonBuilder()
.registerTypeAdapter(LocalDateTime.class, LocalDateTimeAdapter.create(()->DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss.SSS"")))
.create();
```
## NULL→"" 変換用 String ＆ Integerアダプタファクトリ
GsonBuilder#serializeNulls() の意味がなくなる。
```java
Gson gson = new GsonBuilder()
.registerTypeAdapterFactory(new NullStringIntegerToEmptyAdapterFactory())
.create();
```
```java
Gson gson = new GsonBuilder()
.registerTypeAdapterFactory(new NullStringToEmptyAdapterFactory())
.create();
```

---
#### [JSONキーPATHによるJsonElement抽出](pathsearch.md)
#### [JSON書式判定](patternvalidate.md)
#### [除外アノテーション](excludeanotate.md)
