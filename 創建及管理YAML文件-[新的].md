## 一般基礎

### 創建多個 Yaml 文件
首先，在 src底下 或 新建的resouces 資料夾中 新增多個 YAML 文件。

![one](https://media.discordapp.net/attachments/195774113141227520/621707560671510538/unknown.png?width=768&height=387)
![two](https://media.discordapp.net/attachments/195774113141227520/621707601721294879/unknown.png?width=768&height=376)

### 新增映射到該 Yaml 物件

```java
@Resource(locate = "config.yml") // 必須添加 @Resource 以用於定位 jar 內文件位置
public class ConfigYaml extends Configuration { //所有 yaml 映射物件必須繼承 Configuration

    @Prop // 所有值必須加上 @Prop 來代表這是一個 yaml 路徑
    private String name;

    @Prop(path = "boolean") //如果在 @Prop 輸入參數，則使用該參數為路徑。否則使用 field 名稱為路徑。
    private boolean isBoolean;

    @Prop
    private int number;

    /*
        以下為 Getter Method
        你甚至可以直接把變數 public 來直接存取
     */

    public String getName() {
        return name;
    }

    public boolean isBoolean() {
        return isBoolean;
    }

    public int getNumber() {
        return number;
    }
}
```
```java
@Resource(locate = "collector.yml")
public class CollectorYaml extends Configuration {
    
    @Prop
    private List<String> list;
    
    @Prop 
    private Map<String, Integer> map; //回傳路徑下的 key:value

    public List<String> getList() {
        return list;
    }

    public Map<String, Integer> getMap() {
        return map;
    }
}
```

### 註冊 Yaml 文件

現在，在任意位置上註冊 Yaml 文件。

```java
public class TestFunction extends JavaPlugin{

    @Override
    public void onEnable() {
        YamlManager yamlManager = HyperNiteMC.getAPI().getFactory().getConfigFactory(this) //獲取 文件工廠 (參數 this 為 Plugin)
                .register("config.yml", ConfigYaml.class) //註冊文件
                .register("collector.yml", CollectorYaml.class) //註冊文件
                .dump(); //回傳 Yaml 管理器
    }
    
}
```

### 測試及輸出結果

為了測試映射物件有否被注入數值，我們現在嘗試在控制台輸出數值:

```java
public class TestFunction extends JavaPlugin{

    @Override
    public void onEnable() {
        YamlManager yamlManager = HyperNiteMC.getAPI().getFactory().getConfigFactory(this) //獲取 文件工廠 (參數 this 為 Plugin)
                .register("config.yml", ConfigYaml.class) //註冊文件
                .register("collector.yml", CollectorYaml.class) //註冊文件
                .dump(); //回傳 Yaml 管理器

        ConfigYaml configYaml = yamlManager.getConfigAs(ConfigYaml.class); //獲取映射物件

        /*
            文字輸出
         */
        this.getLogger().warning(configYaml.getName());
        this.getLogger().warning(configYaml.getNumber()+"");
        this.getLogger().warning(configYaml.isBoolean()+"");
    }

}
```

成功輸出理想結果。

![result](https://media.discordapp.net/attachments/195774113141227520/621711009190641694/unknown.png)

### 獲取 List / Map 的數值

根據上述方法繼續進行文字輸出測試

```java
public class TestFunction extends JavaPlugin{

    @Override
    public void onEnable() {
        YamlManager yamlManager = HyperNiteMC.getAPI().getFactory().getConfigFactory(this) //獲取 文件工廠 (參數 this 為 Plugin)
                .register("config.yml", ConfigYaml.class) //註冊文件
                .register("collector.yml", CollectorYaml.class) //註冊文件
                .dump(); //回傳 Yaml 管理器

        CollectorYaml collectorYaml = yamlManager.getConfigAs(CollectorYaml.class); //獲取映射物件

        /*
            文字輸出
         */
        this.getLogger().warning(collectorYaml.getList().toString());
        this.getLogger().warning(collectorYaml.getList().get(0)); // 獲取第一行
        this.getLogger().warning(collectorYaml.getMap().toString());
        this.getLogger().warning(collectorYaml.getMap().get("two")+""); // 獲取 two: 的數值

    }

}
```

輸出理想結果。

![resultcollector](https://media.discordapp.net/attachments/195774113141227520/621712446809309194/unknown.png)

**當映射物件類型為 Set / List 時，將自動注入該map的keyset。**

## 注入枚舉(Enum)

架設我需要為 config.yml 的文字定義顏色...

![configwithcolor](https://media.discordapp.net/attachments/195774113141227520/621712980559659009/unknown.png?width=737&height=474)

### Class 內部

```java
@Resource(locate = "config.yml")
public class ConfigYaml extends Configuration {

    @Prop
    private String name;
   
    @Prop
    private ChatColor color; //枚舉數值

    public String getName() {
        return name;
    }

    public ChatColor getColor() {
        return color;
    }
}
```

### 測試及輸出結果

```java
public class TestFunction extends JavaPlugin{

    @Override
    public void onEnable() {
        YamlManager yamlManager = HyperNiteMC.getAPI().getFactory().getConfigFactory(this) //獲取 文件工廠 (參數 this 為 Plugin)
                .register("config.yml", ConfigYaml.class) //註冊文件
                .register("collector.yml", CollectorYaml.class) //註冊文件
                .dump(); //回傳 Yaml 管理器

        ConfigYaml configYaml = yamlManager.getConfigAs(ConfigYaml.class); //獲取映射物件

        /*
            文字輸出
         */
        ConsoleCommandSender sender = Bukkit.getConsoleSender();
        sender.sendMessage(configYaml.getName()); //輸出沒有顏色的文字
        sender.sendMessage(configYaml.getColor()+configYaml.getName()); //輸出帶有顏色的文字

    }

}
```

輸出理想結果。

![resultcolor](https://media.discordapp.net/attachments/195774113141227520/621714942235770916/unknown.png)

## 注入自定義物件

若果需要注入自定義物件，你必須為該物件添加 @Component 以標示為部件。

### 例子如下

![configbox](https://media.discordapp.net/attachments/195774113141227520/621719283403325500/unknown.png)
### 新增自定義部件

現在，新增你的自定義物件，并標註為部件。

```java
@Component //標示為部件
public class Box {

    @Prop //依然需要透過 @Prop 進行注射
    private String name;

    @Prop
    private int size;

    @Prop
    private String category;

    @Prop
    private boolean outline;

    @Override
    public String toString() { // 這邊懶，直接上文字解說
        return "箱子名稱: " + name +
                "\n" +
                "箱子大小: " + size +
                "\n" +
                "箱子類型: " + category +
                "\n" +
                "是否有邊框: " + outline;
    }
}
```

### ConfigYaml 內部

```java
@Resource(locate = "config.yml")
public class ConfigYaml extends Configuration {

    @Prop
    private Box box; //使用自定義物件注入

    public Box getBox() {
        return box;
    }
}
```

### 測試及輸出結果

如下所示

```java
public class TestFunction extends JavaPlugin{

    @Override
    public void onEnable() {
        YamlManager yamlManager = HyperNiteMC.getAPI().getFactory().getConfigFactory(this) //獲取 文件工廠 (參數 this 為 Plugin)
                .register("config.yml", ConfigYaml.class) //註冊文件
                .register("collector.yml", CollectorYaml.class) //註冊文件
                .dump(); //回傳 Yaml 管理器

        ConfigYaml configYaml = yamlManager.getConfigAs(ConfigYaml.class); //獲取映射物件

        /*
            文字輸出
         */
        this.getLogger().warning(configYaml.getBox().toString());

    }

}
```

如圖所得

![boxresult](https://media.discordapp.net/attachments/195774113141227520/621719623158726789/unknown.png)

**你甚至可以在自定義 Class 上使用 枚舉(Enum) 類。**

## 注入含有自定義物件的 Map 類

### 例子如下

假設你不止擁有一個箱子:

![boxesconfig](https://media.discordapp.net/attachments/195774113141227520/621720242246254623/unknown.png?width=619&height=473)

### ConfigYaml 內部

對比前個例子，你只需要轉換成Map類:

```java
@Resource(locate = "config.yml")
public class ConfigYaml extends Configuration {

    @Prop(path = "boxs")
    private Map<String, Box> boxes;

    public Map<String, Box> getBoxes() {
        return boxes;
    }
}
```

### 測試及輸出結果

如下所示

```java
public class TestFunction extends JavaPlugin{

    @Override
    public void onEnable() {
        YamlManager yamlManager = HyperNiteMC.getAPI().getFactory().getConfigFactory(this) //獲取 文件工廠 (參數 this 為 Plugin)
                .register("config.yml", ConfigYaml.class) //註冊文件
                .register("collector.yml", CollectorYaml.class) //註冊文件
                .dump(); //回傳 Yaml 管理器

        ConfigYaml configYaml = yamlManager.getConfigAs(ConfigYaml.class); //獲取映射物件

        /*
            文字輸出
         */
        configYaml.getBoxes().forEach((key, box)->{
            this.getLogger().warning("====="+key+"=====");
            this.getLogger().warning(box.toString());
        });

    }

}
```

如圖所得

![boxesresult](https://media.discordapp.net/attachments/195774113141227520/621721493109211176/unknown.png)


**枚舉 / List / Map 也可以被注入到 Map 類。**

## 其他例子

### 枚舉 List 類

```yaml
colors:
  - GREEN
  - RED
  - AQUA
  - YELLOW
```

```java
@Resource(locate = "config.yml")
public class ConfigYaml extends Configuration {

    @Prop
    private List<ChatColor> colors;

    public List<ChatColor> getColors() {
        return colors;
    }
}
```

```java
ConsoleCommandSender sender = Bukkit.getConsoleSender();
        configYaml.getColors().forEach(chatColor -> sender.sendMessage(chatColor+" hello world"));

```

![resultforenumlist](https://media.discordapp.net/attachments/195774113141227520/621731884363153449/unknown.png)

## 不支援的類型

#### 帶有非String key 的 Map 類

```java
Map<Box, String> map;
Map<Box, Box> map;
```

#### 帶有 自定義 Class 的 Collection 類

```java
List<Box> list;
Set<Box> list;
```

#### 帶有 自定義 Class/ 枚舉 Enum 的 Map / Collection 類 的 Collection 類

```java
List<List<ChatColor>> list;
List<Set<Box> list;
```
