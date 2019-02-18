## 除外アノテーション　@Exclude

JSONシリアライズの対象外にする。

**org.yipuran.gsonhelper.ExcludeWithAnotateStrateg** をGsonBuilder の addSerializationExclusionStrategy で指定して、

JSONシリアライズしたくないクラス・フィールドに、@Exclude を付与する。

```java
import org.yipuran.gsonhelper.Exclude;
public class User {
  public String name;
  @Exclude
  public String address;
}
```
```java
Gson gson = new GsonBuilder().serializeNulls()
.addSerializationExclusionStrategy(new ExcludeWithAnotateStrategy())
.setPrettyPrinting()
.create();
```
toJson 実行結果、User の address フィールドは、JSON として生成されなくなる。

### @Expose との併用
GsonBuilder の excludeFieldsWithoutExposeAnnotation() 実行、<br>
@Expose のみシリアライズするという指定と併用した時、<br>
@Exclude の指定が優先されて、@Expose の付与は無効になる。
