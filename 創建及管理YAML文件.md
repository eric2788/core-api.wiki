## 一般基礎

### 創建多個 Yaml 文件
首先，在 src底下 或 新建的resouces 資料夾中 新增多個 YAML 文件。


config.yml
```yaml
name: "這是在 config.yml 裡面的一個 name 值"
isBoolean: true
number: 999
```

collector.yml
```yaml
list:
  - "line one"
  - "line two"
  - "line three"

map:
  one: 1
  two: 2
  three: 3
```

### 新增映射到該 Yaml 物件

```java
@Resource(locate = "config.yml") // 必須添加 @Resource 以用於定位 jar 內文件位置
public class ConfigYaml extends Configuration { //所有 yaml 映射物件必須繼承 Configuration

    private String name;

    private boolean isBoolean;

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
    
    private List<String> list;
    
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
                .register(CollectorYaml.class) //註冊文件, 若資源路徑同複製路徑可省略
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

    private String name;
   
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

### 例子如下

![configbox](https://media.discordapp.net/attachments/195774113141227520/621719283403325500/unknown.png)
### 新增自定義部件

現在，新增你的自定義物件，并標註為部件。

```java
public class Box {

    private String name;

    private int size;

    private String category;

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

**你甚至可以在自定義物件上使用 枚舉(Enum) 類。**

## 注入含有自定義物件的 Map 類

### 例子如下

假設你不止擁有一個箱子:

![boxesconfig](https://media.discordapp.net/attachments/195774113141227520/621720242246254623/unknown.png?width=619&height=473)

### ConfigYaml 內部

對比前個例子，你只需要轉換成Map類:

```java
@Resource(locate = "config.yml")
public class ConfigYaml extends Configuration {

    private Map<String, Box> boxs;

    public Map<String, Box> getBoxes() {
        return boxs;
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

## 繼承 ConfigurationSerializable 的 bukkit 物件

要存取 ConfigurationSerialzable 物件，首先你必須繼承它。

Yaml 如下:

```yaml
# org.bukkit.Location 是繼承了 ConfigurationSerialzable 的，所以這是他序列化後的路徑和數值。
location:
  ==: org.bukkit.Location
  world: world
  x: 20.0
  y: 55.0
  z: 99.0
  pitch: 33.0
  yaw: 11.0
# org.bukkit.inventory.ItemStack 也是一樣
stack:
  ==: org.bukkit.inventory.ItemStack
  v: 1976
  type: STONE
  amount: 10
  meta:
    ==: ItemMeta
    meta-type: UNSPECIFIC
    display-name: test
    lore:
    - one
    - two
    - three
```

只是像之前一樣寫上去。

```java
@Resource(locate = "config.yml")
public class Config extends Configuration {
    public ItemStack stack;
    public Location location;
}
```

在 onEnable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = HyperNiteMC.getAPI().getFactory().getConfigFactory(this); 
        YamlManager manager = factory.register(Config.class).dump(); 
        Config cf = manager.getConfig(Config.class); 
        Location loc = cf.location;
        getLogger().warning(loc.toString());
        ItemStack stack = cf.stack;
        getLogger().warning(stack.toString());
        ItemMeta meta = stack.getItemMeta();
        getLogger().warning("display name: "+meta.getDisplayName());
        getLogger().warning("lore: "+meta.getLore());
    }
```

輸出結果
![result](https://media.discordapp.net/attachments/415882741092057088/663358475526471692/unknown.png?width=764&height=88)

### ConfigurationSerializable 物件連帶集合

```yaml
stacks:
    one:
      ==: org.bukkit.inventory.ItemStack
      v: 1976
      type: STONE
      amount: 10
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: test
        lore:
        - one
        - two
        - three
    two:
      ==: org.bukkit.inventory.ItemStack
      v: 1976
      type: APPLE
      amount: 10
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: "test two"
        lore:
        - hello
        - world
        - three
```

```java
@Resource(locate = "config.yml")
public class Config extends Configuration {
    public Map<String, ItemStack> stacks;
}
```

```java
@Override
    public void onEnable() {
        ConfigFactory factory = HyperNiteMC.getAPI().getFactory().getConfigFactory(this); 
        YamlManager manager = factory.register(Config.class).dump(); 
        cf = manager.getConfig(Config.class); // get the instance of config class
        cf.stacks.forEach((s, item) -> getLogger().warning(s+": "+item.toString()));
    }
```

結果

![result2](https://media.discordapp.net/attachments/415882741092057088/663359711340527636/unknown.png)






## 不支援的類型

#### 帶有非String key 的 Map 類

```java
Map<Box, String> map;
Map<Box, Box> map;
```

## 防止一些數值被當成映射物件注射

只需要為該數值添加 @JsonIgnore

```java
@JsonIgnore
private String ownValue = "own value"
```

_參考來源: [ConfigDTO](https://github.com/eric2788/ConfigDTO/wiki)_