### 創建多個 YAML 文件

首先，在 src底下 或 新建的resouces 資料夾中 新增多個 YAML 文件。

![create1](https://cdn.discordapp.com/attachments/195774113141227520/583979708702785566/unknown.png)

![create2](https://cdn.discordapp.com/attachments/195774113141227520/583979924109656066/unknown.png)

### 新增一個 Class 并 extends **ConfigSetter**

#### ConfigSetter 內部

```java
public abstract class ConfigSetter {
    private Plugin plugin;
    private List<String> configs = new ArrayList();

    public ConfigSetter(Plugin plugin, String... configs) {
        this.plugin = plugin;
        this.configs.addAll(List.of(configs));
    }

    public abstract void loadConfig(Map<String, FileConfiguration> var1);

    public Map<String, Object> variablesMap() {
        return Map.of();
    }

    public Plugin getPlugin() {
        return this.plugin;
    }

    public List<String> getConfigs() {
        return this.configs;
    }
}
```

#### 使用

```java
public class TestConfig extends ConfigSetter {

    private boolean settings;

    public TestConfig(Plugin plugin) {
        super(plugin, "config.yml", "messages.yml"); //由API幫你自動生成 yml 並放入快取
    }

    @Override
    public void loadConfig(Map<String, FileConfiguration> map) { //這邊進行 Config 加載
        FileConfiguration config = map.get("config.yml"); //從快取為你拿出 yml
        settings = config.getBoolean("settings"); //數據獲取示範;
    }

    @Override //可選使用
    public Map<String, Object> variablesMap() {
        return Map.of("settings",settings);
    }
}
```

### 註冊并使用

透過從 API 註冊 ConfigSetter 獲取 ConfigManager 來使用。

```java
public class TestFunction extends JavaPlugin {
   
    @Override
    public void onEnable() {
        ConfigManager configManager = HyperNiteMC.getAPI().registerConfig(new TestConfig(this)); // 註冊 ConfigSetter
        configManager.setMsgConfig("messages.yml"); //指定 訊息 YAML 文件
        configManager.setMsgConfig("messages.yml","general-prefix"); // 指定 訊息 YAML 文件 并 指定 Prefix 路徑
        ConsoleCommandSender console = Bukkit.getConsoleSender();
        String result = configManager.getMessage("settings"); // 從 messages.yml 獲取此路徑 含 prefix 的訊息
        String resultNoPrefix = configManager.getPureMessage("settings"); // 從 messages.yml 獲取此路徑 不含 prefix 的訊息
        Optional<Boolean> booleanOptional = configManager.getData("settings",Boolean.class); // 從剛剛的 variablesMap 返回 optional 變量
        boolean var = booleanOptional.orElse(false); // 變量為 null 則返回 false, 否則返回本身數值
        console.sendMessage(ChatColor.GREEN + result.replace("<boolean>",var+"")); //發送 Console 訊息
        console.sendMessage(ChatColor.YELLOW + resultNoPrefix.replace("<boolean>",var+""));
    }
}
```

### 輸出結果

![result](https://i.gyazo.com/af631b4f586550465e186a522dacc8a7.png)


***

## 透過 ConfigManager 獲取 List / Set / Map 變量

### 再次設定如下

![config](https://cdn.discordapp.com/attachments/195774113141227520/583984291881680896/unknown.png)

### TestConfig 內部

```java
public class TestConfig extends ConfigSetter {

    private boolean settings;
    private List<String> list;
    private Map<String,Object> map;

    public TestConfig(Plugin plugin) {
        super(plugin, "config.yml", "messages.yml"); //由API幫你自動生成 yml 並放入快取
    }

    @Override
    public void loadConfig(Map<String, FileConfiguration> map) { //這邊進行 Config 加載
        FileConfiguration config = map.get("config.yml"); //從快取為你拿出 yml
        settings = config.getBoolean("settings"); //數據獲取示範;
        list = config.getStringList("list");
        this.map = config.getConfigurationSection("map").getValues(false);

    }

    @Override //可選使用
    public Map<String, Object> variablesMap() {
        return Map.of(
                "settings",settings,
                "list",list,
                "map",map
        );
    }
}
```

### 註冊并使用

```java
public class TestFunction extends JavaPlugin {
    private static ConfigManager configManager; //創建 ConfigManager 的 static 變數

    public static ConfigManager getConfigManager() { //創建獲取該 ConfigManager 的 static 方法
        return configManager;
    }

    @Override
    public void onEnable() {
        configManager = HyperNiteMC.getAPI().registerConfig(new TestConfig(this));
        configManager.setMsgConfig("messages.yml"); //指定 訊息 YAML 文件
        configManager.setMsgConfig("messages.yml","general-prefix"); // 指定 訊息 YAML 文件 并 指定 Prefix 路徑
        ConsoleCommandSender console = Bukkit.getConsoleSender();
        List<String> stringList = configManager.getDataList("list",String.class); // 獲取 variablesMap 內的 List
        Map<String,Object> objectMap = configManager.getDataMap("map",String.class,Object.class); // 獲取 variablesMap 內的 map
        console.sendMessage(ChatColor.GOLD + "===== List =====");
        stringList.forEach(line->console.sendMessage(ChatColor.GREEN + line));
        console.sendMessage(ChatColor.GOLD + "===== ==== =====");
        console.sendMessage(ChatColor.GOLD + "===== Map =====");
        objectMap.forEach((k,v)->console.sendMessage(ChatColor.YELLOW + k+": "+v.toString()));
        console.sendMessage(ChatColor.GOLD + "===== === =====");
    }
}
```

### 輸出結果

![result2](https://i.gyazo.com/c91384fd1d81ec6d3eadba7a0fafae1d.png)



