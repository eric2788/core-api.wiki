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
@Prefix(path = "prefix") //在這邊定義 Prefix 路徑, 若果沒有則自動用 Core 內置的 prefix
@Resource(locate = "config.yml")
public class ConfigYaml extends MessageConfiguration {
  // 可為空
}
```

### 輸出結果

```java
ConsoleCommandSender sender = Bukkit.getConsoleSender();
sender.sendMessage(configYaml.getPure("warning"));
```

![warn](https://media.discordapp.net/attachments/195774113141227520/622055719482687488/unknown.png)

## 帶有前綴的訊息

做法，很簡單，只需要使用get方法而非getPure

```java
@Prefix(path = "prefix")
@Resource(locate = "config.yml")
public class ConfigYaml extends MessageConfiguration {
}
```

### 輸出結果

```java
ConsoleCommandSender sender = Bukkit.getConsoleSender();
sender.sendMessage(configYaml.get("warning"));
sender.sendMessage(configYaml.get("enabled"));
```

![prefixed](https://media.discordapp.net/attachments/195774113141227520/622057098833952788/unknown.png)

### List 訊息

```java
configYaml.getList(String 路徑); // 存取帶有前綴的訊息列表
configYaml.getPureList(String 路徑); //存取不帶有前綴的訊息列表
```

