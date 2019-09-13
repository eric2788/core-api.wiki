## 基礎
**在閱讀本文之前，請先確保你已經完成閱讀 「如何創建及管理Yaml文件」。**

### 映射訊息文件

假設 config.yml 如下
```yaml
prefix: "&e前綴// &a" #可以使用顏色
enabled: "插件加載完成!"
warning: "&4你的插件出現了警告!"
```

首先，我們需要從繼承 Configuration 改成 繼承 MessageConfiguration。

```java
@Prefix(path = "prefix") //在這邊定義 Prefix 路徑
@Resource(locate = "config.yml")
public class ConfigYaml extends MessageConfiguration {

    @Prop
    private String enabled;
    
    @Prop
    private String warning;

    public String getEnabled() {
        return enabled;
    }

    public String getWarning() {
        return warning;
    }
    
}
```

### 輸出結果

```java
ConsoleCommandSender sender = Bukkit.getConsoleSender();
sender.sendMessage(configYaml.getWarning());
```

![warn](https://media.discordapp.net/attachments/195774113141227520/622055719482687488/unknown.png)

**自定義物件 / List / Map 均可以應用於 MessageConfiguration 內。(詳見上一篇)**

## 帶有前綴的訊息

做法，很簡單，只需要在該變數上方添加 @Prefixed.

```java
@Prefix(path = "prefix")
@Resource(locate = "config.yml")
public class ConfigYaml extends MessageConfiguration {

    @Prefixed
    @Prop
    private String enabled;

    @Prop
    private String warning;

    public String getEnabled() {
        return enabled;
    }

    public String getWarning() {
        return warning;
    }
}
```

如果想全部翻譯，則可直接在 Class 上添加。

```java
@Prefixed
@Prefix(path = "prefix") //在這邊定義 Prefix 路徑
@Resource(locate = "config.yml")
public class ConfigYaml extends MessageConfiguration {
    
    @Prop
    private String enabled;

    @Prop
    private String warning;

    public String getEnabled() {
        return enabled;
    }

    public String getWarning() {
        return warning;
    }
}
```

### 輸出結果

```java
ConsoleCommandSender sender = Bukkit.getConsoleSender();
sender.sendMessage(configYaml.getWarning());
sender.sendMessage(configYaml.getEnabled());
```

![prefixed](https://media.discordapp.net/attachments/195774113141227520/622057098833952788/unknown.png)

### 排除 Prefix

假設在一個映射物件上，你希望把所有訊息都加前綴，但你卻不想讓某一個訊息有前綴,

```yaml
prefix: "&e前綴// &a" #可以使用顏色
enabled: "插件加載完成!" #需要前綴
warning: "&4你的插件出現了警告!" #不需要前綴
hello: "插件已被啟用了!!" #需要前綴
```

那麼我們可以讓你不想加前綴的變數單獨加上 @UnPrefixed

```java
@Prefixed
@Prefix(path = "prefix")
@Resource(locate = "config.yml")
public class ConfigYaml extends MessageConfiguration {

    @Prop
    private String enabled;

    @UnPrefixed
    @Prop
    private String warning;
    
    @Prop
    private String hello;

    public String getEnabled() {
        return enabled;
    }

    public String getWarning() {
        return warning;
    }

    public String getHello() {
        return hello;
    }
}
```

輸出結果

```java
ConsoleCommandSender sender = Bukkit.getConsoleSender();
sender.sendMessage(configYaml.getWarning());
sender.sendMessage(configYaml.getHello());
sender.sendMessage(configYaml.getEnabled());
```

![unprefix](https://media.discordapp.net/attachments/195774113141227520/622060719709618176/unknown.png)

**以上均適用於自定義物件上**
**任何變數一旦被@UnPrefixed後，其子組件將不能再添加前綴。**

