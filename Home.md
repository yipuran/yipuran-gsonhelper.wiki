## GenericMapDeserializer の使用方法
```java
Gson gson = new GsonBuilder()
.registerTypeAdapter(new TypeToken<Map<String, Object>>(){}.getType()
                     , new GenericMapDeserializer())
.serializeNulls().create();
Map<String, Object> map
 = gson.fromJson(string, new TypeToken<Map<String, Object>>(){}.getType());
```
