# AutoPathSerializer
**org.yipuran.gsonhelper.serialize.AutoPathSerializer&lt;T&gt;**

**org.yipuran.gsonhelper.JsonPath**

JSONーPath をアノテーションで属性フィールドに付与したオブジェクトをシリアライズした時に、JSON-Path に従ったツリー構造でJSON を生成する。
```java
public class Example{
   @JsonPath("$.A")
   public String astr;

   @JsonPath("$.A.B")
   public String bstr;
}
```
上記のクラス定義の場合に、以下のようなJSONを生成する。
```json
{
  "A":{
    "astr" : "aaa",
    "B":{
       "bstr" : "bbb"
    }
  }
}
```
GsonBuilder で、AutoPathSerializer をセットする
```java
Gson gson = new GsonBuilder()
          .serializeNulls()
          .registerTypeAdapter(Sample.class, new AutoPathSerializer<Sample>())
          // .setPrettyPrinting()
          .create();
```
Gson が toJson で JsonWriter を指定する場合は、setPrettyPrinting()は機能を果たさないので、
JsonWriter で setIndent を実行する。
```java
try(JsonWriter writer = new JsonWriter(new PrintWriter(System.out))){
    writer.setIndent("  ");
    gson.toJson(sample, TypeToken.get(Sample.class).getType(), writer);
    writer.flush();
}catch(IOException e){
    e.printStackTrace();
}
```
## 複雑な例
**Sample.class**
```java
import com.google.gson.annotations.SerializedName;
import org.yipuran.gsonhelper.JsonPath;
/**
 * Sample
 */
public class Sample{
	public String title;

	@JsonPath("$.A")
	public String astr;

	@JsonPath("$.A")
	public int avalue;

	@JsonPath("$.A")
	public boolean aflg;


	@JsonPath("$.B")
	public String bstr;

	@JsonPath("$.B.C")
	public String cstr;

	@JsonPath("$.B.C")
	@SerializedName("cpv")
	public int cvalue;
}
```
@SerializedName の指定は機能する。

**SampleParent.class**
```java
import java.util.List;
/**
 * SampleParent
 */
public class SampleParent{
	public String title;
	public Sample sample;
	public List<Sample> sampleAry;
}
```
**Sample変数と、Sampleリストを持っている SampleParent シリアライズした例**
```json
{
  "title": "root",
  "sample": {
    "title": "タイトル",
    "A": {
      "astr": "test-a",
      "avalue": 124,
      "aflg": true
    },
    "B": {
      "bstr": "test-b",
      "C": {
        "cstr": "c",
        "cpv": 83
      }
    }
  },
  "sampleAry": [
    {
      "title": "ix-0",
      "A": {
        "astr": "aaa",
        "avalue": 1024,
        "aflg": false
      },
      "B": {
        "bstr": "bbb",
        "C": {
          "cstr": "ccc",
          "cpv": 15
        }
      }
    },
    {
      "title": "ix-1",
      "A": {
        "astr": "a1",
        "avalue": 24,
        "aflg": true
      },
      "B": {
        "bstr": "b1",
        "C": {
          "cstr": "c1",
          "cpv": 56
        }
      }
    }
  ]
}
```
