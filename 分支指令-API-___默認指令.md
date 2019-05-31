### 前言

透過本 API 架構一個分支指令系統并不困難。

### 創建兩個分支指令

第一個為 獲取頭顱 的指令。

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

第二個為 獲取界面 的指令

```java
public class InventoryTestCommand extends CommandNode {
    public InventoryTestCommand(CommandNode parent) {
        super(parent, "inv", null, "inventory test command", null);
    }

    @Override
    public boolean executeCommand(@Nonnull CommandSender commandSender, @Nonnull List<String> list) {
        if (!(commandSender instanceof Player)) return false;
        Player player = (Player) commandSender;
        ItemStack apple = new ItemStack(Material.APPLE);
        ItemStack diamond = new ItemStack(Material.DIAMOND);
        ItemStack gold = new ItemStack(Material.GOLD_INGOT);
        Inventory inventory = new InventoryBuilder(5,"&e測試背包") //5行界面
                .center(gold) //中央位置
                .fillRow(1,apple) //填滿第一行物品
                .fillRow(5,diamond) //填滿第五行物品
                .build();
        player.openInventory(inventory);
        return false;
    }

    @Override
    public List<String> executeTabCompletion(@Nonnull CommandSender commandSender, @Nonnull List<String> list) {
        return null;
    }
}
```

### 創建默認指令 (DefaultCommand)

#### 其構成元素如下

![constructor](https://i.gyazo.com/96d4ac4e20a0ef6342b2a33d7a3579c3.png)

#### 使用

```java
public class TestFuncCoreCommand extends DefaultCommand {

    public TestFuncCoreCommand() {
        super(null, "test-function", null, "test-function commands");
        this.addSub(new SkullCommand(this));
        this.addSub(new InventoryTestCommand(this));
    }
}
```

#### 註冊

只需要註冊主指令(則 Parent Command 為 null)即可。

```java
public class TestFunction extends JavaPlugin {
    @Override
    public void onEnable() {
        HyperNiteMC.getAPI().getCommandRegister().registerCommand(this,new TestFuncCoreCommand()); //若果父類指令節點不為 null , 則不能註冊為主指令。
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
  test-function: #指令名稱
    aliases: [testf, tesftfunc, tf] #縮寫指令
    description: test command # 指令介紹(可選)
```

### 演示結果

自動完成

![tab](https://cdn.discordapp.com/attachments/195774113141227520/583991248013099020/unknown.png)

當輸入 DefaultCommand 時，自動生成幫助訊息并發送。

![helpout](https://gyazo.com/6ff44519931174770221eb9b82ee10f4.gif)

##### *輸入未知的分支指令時，系統亦將自動發送幫助訊息。

***

## Placeholder 的使用

在 Placeholder 中， 我們經常使用的有 <必須佔位符> 和 [可選佔位符]，即有必填的參數和非必填的參數。

### 演示如下

```java
public class SayHelloCommand extends CommandNode {
    public SayHelloCommand(CommandNode parent) {
        super(parent, "hello", null, "say hello to people", "<player> [messages]");
    }

    @Override
    public boolean executeCommand(@Nonnull CommandSender commandSender, @Nonnull List<String> list) {
        String name = list.get(0); //獲取 第一個 參數
        Player target = Bukkit.getPlayerExact(name);
        if (target == null){
            commandSender.sendMessage("target is not online!");
            return true;
        }
        if (list.size() > 1){ // 當含有 messages 參數時
            list.remove(0);
            String messages = String.join(" ",list);
            target.sendMessage(ChatColor.GREEN + commandSender.getName()+" §7-> "+ ChatColor.YELLOW +target.getName()+"§f: "+messages);
        }else{
            target.sendMessage(ChatColor.GREEN + commandSender.getName()+" §7-> "+ ChatColor.YELLOW +target.getName()+"§f: hello!");
        }
        return true;
    }

    @Override
    public List<String> executeTabCompletion(@Nonnull CommandSender commandSender, @Nonnull List<String> list) {
        return null;
    }
}
```

#### DefaultCommand

```java
public class TestFuncCoreCommand extends DefaultCommand {

    public TestFuncCoreCommand() {
        super(null, "test-function", null, "test-function commands");
        this.addSub(new SkullCommand(this));
        this.addSub(new InventoryTestCommand(this));
        this.addSub(new SayHelloCommand(this));
    }
}
```

### 演示結果

#### 幫助訊息

![help](https://gyazo.com/01035f80d51be4b1a5eb4446e61f6d28.gif)

#### 缺少參數時


##### *它只會提示帶有尖括號(必填佔位符)的參數缺失。


![arg](https://gyazo.com/f39c0551f911367daaf11df6b9443c22.gif)

#### 只輸入 玩家名稱

![player](https://gyazo.com/5a13ec15423c0ffc90160c6944730bb7.gif)

![console](https://gyazo.com/99f116592b767c889e81e9ed1617f8aa.gif)

#### 輸入連帶訊息

![player2](https://gyazo.com/2b0796f47bc4a16e3bf177fac626a7cd.gif)

![console2](https://gyazo.com/7b970fb774953d61322cbad524846890.gif)


***

### 點擊執行

在幫助訊息點擊指令可自動運行。

#### 不含 Placeholder 時

當點擊沒有 placeholder 的指令時，將會直接運行指令。

![have-placeholer](https://gyazo.com/65caccb90a571d0ee1e69d3f6e9804d3.gif)

#### 含 Placeholder 時

當點擊沒有 placeholder 的指令時，將會在聊天欄自動填入指令內容。

![do-not-have-placeholder](https://gyazo.com/3b60884a41b9829fb93a8912a11c3fff.gif)

***

### 建造器

- [DefaultCommandBuilder](https://github.com/eric2788/HNMC-Core-API/wiki/%E5%88%86%E6%94%AF%E6%8C%87%E4%BB%A4-API-___%E5%BB%BA%E9%80%A0%E5%99%A8#defaultcommandbuilder)
