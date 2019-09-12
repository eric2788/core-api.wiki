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
    private Map<String, String> map; //回傳路徑下的 key:value

    public List<String> getList() {
        return list;
    }

    public Map<String, String> getMap() {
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


