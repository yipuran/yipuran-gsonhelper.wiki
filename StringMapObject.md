# StringMapObject
**org.yipuran.gsonhelper.util.StringMapObject**

fromJsonで作成した Map<String, Object> を JSONキーのPATHで値（Object)を総称型（Generic）で閲覧するためのメソッドを提供する。

## メソッド
### JSONキーのPATH、PATHを構成する区切り文字を指定して参照
```Java
public <T> T search(String path, Character separator)
```
### JSONキーのPATHを探索順に並べて参照
```Java
public <T> T search(String...keys)
```
### 配列の参照について、

**'key[n]'** の様に配列インデックス**[ｎ]**を付与して参照する。

### 参照する値の型
以下、３種類と、Map or List になる。

- String
- Long または long
- Double または double
- Boolean または boolean

null は、そのままnullとして参照するので、long , double , boolean で参照してはいけない。

## 使用例
sample.json
```json
{
   "title": "title-message",
   "length": 124.08,
   "rule":{
      "required": true,
      "value": 16,
      "group:[
          "Red", "Green", "Blue"
      ],
      "subset":{
          "name": "apple",
          "active": false,
          "price": 180,
          "width": 12.32,
          "score":[ 12, 34, 87 ]
      }
   }
}
```
**org.yipuran.gsonhelper.serialize.GenericMapDeserializer** をデシリアライザに指定して
gson を用意して、JSON を fromJson で読込む。
```java
Gson gson = new GsonBuilder()
	.registerTypeAdapter(new TypeToken<Map<String, Object>>(){}.getType(), new GenericMapDeserializer())
	.setPrettyPrinting().serializeNulls()
	.create();

Map<String, Object> map = gson.fromJson(str,new TypeToken<Map<String, Object>>(){}.getType());
```
**StringMapObject の生成**
```java
StringMapObject sm = new StringMapObject(map);
```
**PATH による参照**
```java
String name = sm.search("rule.subset.name", '.');
boolean required = sm.search("rule/subset/required", '/');
Long price = sm.search("rule/subset/price", '/');
double width = sm.search("rule.subset.width", '.');
long value = sm.search("rule/value", '/');
String title = sm.seatch("title", '.');
Double length = sm.seatch("length", '.');
String group0 = sm.search("rule/group[0]", '/'); // "Red"
String group1 = sm.search("rule/group[1]", '/'); // "Green"
String group2 = sm.search("rule.group[2]", '.'); // "Blue"
Map<String, Object> subset = sm.search("rule/subset", '/');
List<Long> score = sm.seatch("rule/subset/score", '/');
```
**キー配列 による参照**
```java
String name = sm.search("rule", "subset", "name");
boolean required = sm.search("rule", "subset", "required");
Long price = sm.search("rule", "subset", "price");
double width = sm.search("rule", "subset", "width");
long value = sm.search("rule", "value");
String title = sm.seatch("title");
Double length = sm.seatch("length");
String group0 = sm.search("rule", "group[0]"); // "Red"
String group1 = sm.search("rule", "group[1]"); // "Green"
String group2 = sm.search("rule", "group[2]"); // "Blue"
Map<String, Object> subset = sm.search("rule", "subset");
List<Long> score = sm.seatch("rule", "subset", "score");
```
