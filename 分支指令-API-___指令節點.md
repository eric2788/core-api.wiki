### 其構成要素如下

![constructor](https://i.gyazo.com/880d116c60950a3f5bbd3ca2f5879752.png)

### 一般使用方式

這是獲取自己頭顱的指令。

```java
public class SkullCommand extends CommandNode {
    public SkullCommand(CommandNode parent) {
        super(parent, "skull", null, "get the skull item", null);
    }

    @Override
    public boolean executeCommand(@Nonnull CommandSender commandSender, @Nonnull List<String> list) {
        if (!(commandSender instanceof Player)) return false;
        Player player = (Player) commandSender;
        ItemStack skull = new ItemStackBuilder(Material.PLAYER_HEAD)
                .displayName(ChatColor.GOLD+player.getName())
                .lore(ChatColor.AQUA+player.getName()+"的頭！！")
                .head(player.getUniqueId())
                .build();
        player.getInventory().addItem(skull);
        player.sendMessage(ChatColor.AQUA+"你的頭已送達。");
        return true;
    }

    @Override
    public List<String> executeTabCompletion(@Nonnull CommandSender commandSender, @Nonnull List<String> list) {
        return null;
    }
}
```

### 註冊

Main Class

```java
public class TestFunction extends JavaPlugin {

    @Override
    public void onEnable() {
        HyperNiteMC.getAPI().getCommandRegister().registerCommand(this,new SkullCommand(null)); //若果父類指令節點不為 null , 則不能註冊為主指令。 
    }
}
```

plugin.yml

```yaml
name: TestFunction #插件名稱
main: com.ericlam.test.main.TestFunction #Main class 定位
version: 0.0.1 # 版本
api-version: "1.13"# 1.13 專用 (例如需要用到頭顱時要添加這個)
depend: # 依賴插件 , 你也可以寫成 depend: [plugin1, plugin2]
  - ProtocolLib
  - HyperNiteMC-Core
commands: #指令列表
  skull:
    description: get the skull
```

### 演示結果

![show](https://gyazo.com/ca26c6921fa8b770ba218fefef321509.gif)


***

### 建造器

- [CommandNodeBuilder](https://github.com/eric2788/HNMC-Core-API/wiki/%E5%88%86%E6%94%AF%E6%8C%87%E4%BB%A4-API-___%E5%BB%BA%E9%80%A0%E5%99%A8#commandnodebuilder)

- [AdvCommandNodeBuilder](https://github.com/eric2788/HNMC-Core-API/wiki/%E5%88%86%E6%94%AF%E6%8C%87%E4%BB%A4-API-___%E5%BB%BA%E9%80%A0%E5%99%A8#advcommandnodebuilder)

