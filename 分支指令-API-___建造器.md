# 序言

若果不想每次都需要透過 extends 創建指令從而導致 需要創建大量的 Class (如圖), 可考慮使用本建造器。

![list](https://i.gyazo.com/e4efd2392625069454f0820933f6eeb2.png)

***

## CommandNodeBuilder

創建 CommandNode 的 建造器。

### Java文件

![javadocs](https://i.gyazo.com/7f376ba6a3b4854b496194860d6904e1.png)

### 演示如下

#### 頭顱指令

透過 extends 創建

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

透過 builder 創建

```java
CommandNode skullCommand = new CommandNodeBuilder("skull")
                .description("get the skull item")
                .execute((commandSender, list) -> {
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
                }).build();
```
#### 背包指令

透過 extends 創建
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

透過 builder 創建

```java
CommandNode invCommand = new CommandNodeBuilder("inv")
                .description("inventory test command")
                .execute((commandSender, list) -> {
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
                }).build();
```

#### Say hello 指令

透過 extends 創建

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

透過 builder 創建

```java
CommandNode sayHelloCommand = new CommandNodeBuilder("hello")
                .description("say hello to people")
                .placeholder("<player> [messages]")
                .execute((commandSender, list) -> {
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
                }).build();
```

***

## AdvCommandNodeBuilder

AdvCommandNodeBuilder 與 CommandNodeBuilder 不同的是，它在創建的時候會直接指定 CommandSender 的哪一方可以使用該指令。

一旦鎖定了某一方，其他方則無法使用該指令。

若沒有鎖定何方，則默認為所有 CommandSender 都可以使用該指令。

### Java文件

![javadocs2](https://i.gyazo.com/815202edf93beea7b8f327dae29785c1.png)

### 演示如下

承上，由於我們的 skull 和 inv 指令 都規定了 只有 玩家才可使用，因此我們在使用普通的 CommandNodeBuilder 時都需要 進行 ifelse 檢測和形態轉換。

透過 AdvCommandNodeBuilder, 我們可以使用如下

#### Skull 指令

```java
 CommandNode skullCommand = new AdvCommandNodeBuilder<Player>("skull")
                .description("get the skull item")
                .execute((player, list) -> { //無需進行形態轉換
                    ItemStack skull = new ItemStackBuilder(Material.PLAYER_HEAD)
                            .displayName(net.md_5.bungee.api.ChatColor.GOLD+player.getName())
                            .lore(net.md_5.bungee.api.ChatColor.AQUA+player.getName()+"的頭！！")
                            .head(player.getUniqueId())
                            .build();
                    player.getInventory().addItem(skull);
                    player.sendMessage(net.md_5.bungee.api.ChatColor.AQUA+"你的頭已送達。");
                    return true;
                }).build();
```

#### inv 指令

```java
CommandNode invCommand = new AdvCommandNodeBuilder<Player>("inv")
                .description("inventory test command")
                .execute((player, list) -> {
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
                }).build();
```

***

## DefaultCommandBuilder

創建 DefaultCommand 的建造器。

### Java 文件

![javadocs3](https://i.gyazo.com/967413b1c448a6b835cd8e9c6b680aab.png)

### 演示如下

透過 extends 創建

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

透過 builder 創建

```java
DefaultCommand testfuncCore = new DefaultCommandBuilder("test-function")
                .description("test-function commands")
                .children(skullCommand, invCommand, sayHelloCommand)
                .build();
```

註冊

```java
public class BuilderCommandCreate {
    private JavaPlugin plugin;
    private DefaultCommand defaultCommand;

    public BuilderCommandCreate(JavaPlugin plugin) {
        this.plugin = plugin;
    }

    public void createCommand(){
        CommandNode skullCommand = new AdvCommandNodeBuilder<Player>("skull")
                .description("get the skull item")
                .execute((player, list) -> {
                    ItemStack skull = new ItemStackBuilder(Material.PLAYER_HEAD)
                            .displayName(net.md_5.bungee.api.ChatColor.GOLD+player.getName())
                            .lore(net.md_5.bungee.api.ChatColor.AQUA+player.getName()+"的頭！！")
                            .head(player.getUniqueId())
                            .build();
                    player.getInventory().addItem(skull);
                    player.sendMessage(net.md_5.bungee.api.ChatColor.AQUA+"你的頭已送達。");
                    return true;
                }).build();
        CommandNode invCommand = new AdvCommandNodeBuilder<Player>("inv")
                .description("inventory test command")
                .execute((player, list) -> {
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
                }).build();
        CommandNode sayHelloCommand = new CommandNodeBuilder("hello")
                .description("say hello to people")
                .placeholder("<player> [messages]")
                .execute((commandSender, list) -> {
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
                }).build();
        this.defaultCommand = new DefaultCommandBuilder("test-function")
                .description("test-function commands")
                .children(skullCommand, invCommand, sayHelloCommand)
                .build();
    }
    
    public void register(){
        HyperNiteMC.getAPI().getCommandRegister().registerCommand(plugin,defaultCommand);
    }
}
```

```java
public class TestFunction extends JavaPlugin {
    @Override
    public void onEnable() {
        BuilderCommandCreate commands = new BuilderCommandCreate(this);
        commands.createCommand();
        commands.register();
    }
}
```
