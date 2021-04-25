## Javadoc
[yipuran-gsonhelper-doc.zip](https://github.com/yipuran/yipuran-gsonhelper/files/6371990/yipuran-gsonhelper-doc.zip)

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
.registerTypeAdapter(LocalDate.class, LocalDateAdapter.of("yyyy/MM/dd"))
.create();
```
## LocalDateTime Adapter
```java
Gson gson = new GsonBuilder()
.registerTypeAdapter(LocalDateTime.class, LocalDateTimeAdapter.of("yyyy/MM/dd HH:mm:ss.SSS"))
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
#### [JSONキーPATHによるJsonElement抽出](pathsearch)
#### [JSONキー＆値の取得操作（JsonView）](jsonview)
#### [JSON書式判定](patternvalidate)
#### [除外アノテーション](excludeanotate)
#### [汎用デシリアライズ](genericdeserialize)
#### [MalformedExceptionの捕捉](malformedcatch)
#### [Big JSON Arrayの読込み](jsonarrayparse)
#### [AutoPathSerializer](AutoPathSerializer)
#### [StringMapObject](StringMapObject)
