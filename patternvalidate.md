## JSON書式判定
書式として扱う JSON素材に対して任意のJSONが、書式のJSONを満たす key を持っているか判定する

### org.yipuran.gsonhelper.JsonPattern

### JsonPattern が扱うJSON の キー Path 表現
階層を ":" で連結した表現、"{ A:{ B:2 } }" の A の下の B は、 "A:B" と表現する。
これは、不一致の状況、一致状況、無視されたキー、等を取得したキーの表現で使用される。

#### JsonPattern が判定したJSON要素を enum定義
JsonType（enum定義）は、以下のとおり定義されている。
これは、不一致の状況、一致状況、無視されたキー、等を取得した結果で表現される
```java
       public enum JsonType{
          STRING, NUMBER, BOOLEAN, ARRAY, OBJECT, NULL;
       }
```

#### 書式JSON の読込み
インスタンス生成、コンストラクタに String で渡すか、java.io.Reader を渡す。
```java
JsonPattern pattern = new JsonPattern("{ a:1, b:'name', c:false, d:{ e:'E' }");
```

#### バリデーションチェック
validate(String) または、validate(java.io.Reader) メソッドで判定対象を指定して戻り値 boolean で判定する。
戻り値 false が書式のキーと値の型を満たすことを示しており、true が書式を満たさないことを示す。
```java
boolean b = pattern.validate("{ a:0, b:'beta', c:true, d:{ e:'', ee:4 }, f:2");
// b is false
boolean b = pattern.validate("{ a:0, c:true, d:{ ee:4 }, f:2");
// b is true
```

**バリデーションチェックの種類**

| 種類        | チェック方法説明 |
|:----------|:------------|
| 必須チェック | コンストラクタで指定するJSON のキーを必須項目として、validateメソッドが指定するJSONで必須のキーが存在するかをチェックする  |
| 省略可能 | 上記必須チェックの制限を打ち破るものとして、コンストラクタで指定したキーでも省略可能とする為に、JsonPatternインスタンス追加メソッド、addOptionalで後から追加する。<br>例）<br>JsonPattern pattern = new JsonPattern("{ a:1, b:'name', c:false, d:{ e:'E' }").addOptional("d:e"); |
| 正規表現  | キー(Path)に対して正規表現を、JsonPatternインスタンスに追加する。<br>例）<br>JsonPattern pattern = new JsonPattern("{ a:1, b:'name', c:false, d:{ e:'E' }").addRegExpress("d:e", regexstring); |
|最小値、最大値| 数値として記述する value の最小値、最大値のチェックをJsonPatternインスタンスに追加する。<br>例）<br>JsonPattern pattern = new JsonPattern("{ a:1, b:'name', c:false, d:{ e:'E' }").addMinValue("a", 1).addMaxValue("a", 10);　|


#### 不一致のキーと JsonType（enum定義）の Entryリストを参照
```java
List<Entry<String, JsonType>> list = pattern.unmatches();
```
#### 一致のキーと JsonType（enum定義）の Entryリストを参照
```java
List<Entry<String, JsonType>> list = pattern.matches();
```
#### 指定JSON書式に存在しない、キーと JsonType（enum定義）の Entryリストを参照
``` java
List<Entry<String, JsonType>> list = pattern.ignores();
```
#### 指定JSON書式のキーと JsonType（enum定義）の Mapを参照
```java
 Map<String, JsonType> map = pattern.getPatternMap();
```
#### 書式に従ったサンプルJSON の生成
```java
 String sample = pattern.format();
```
生成されるJSON は、JsonType（enum定義）に沿って以下の default値（value）で生成される。

|JsonType|生成される値|
|:-|:-|
|JsonType.STRING|"" 空文字|
|JsonType.NUMBER|0|
|JsonType.BOOLEAN|false|
|JsonType.ARRAY|[]  空の 配列、但し中身がある場合は展開生成される|
|JsonType.OBJECT|{}  空の Object、但し中身がある場合は展開生成される|
|JsonType.NULL|null|

生成されるJSON文字列は。Google gson の setPrettyPrinting() で整形した文字列である。

生成する対象のJsonType プリミティブ型については、上記の default値ではなく
JsonPattern インスタンスを返す setメソッドで変更することができる。
<b>setDefaultBoolean(boolean), setDefaultString(String), setDefaultNumber(Number)</b>
 メソッドをチェイン（連結）して使用する。
```
 例）JsonType.BOOLEAN に対して、true  値、
     JsonType.NUMBER  に対して、2.75 （小数点）
     JsonType.STRING  に対して、"_"
```
で、format() で JSON文字列を生成する場合、、
以下のコード
```java
  JsonPattern pattern = new JsonPattern(reader)
                      .setDefaultBoolean(true)
                      .setsetDefaultNumber(2.75)
                      .setDefaultString("_");
  String sample = pattern.format();
```
