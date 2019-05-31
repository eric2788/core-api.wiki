# 序言

若果不想每次都需要透過 extends 創建指令從而導致 需要創建大量的 Class (如圖), 可考慮使用本建造器。

![list](https://i.gyazo.com/e4efd2392625069454f0820933f6eeb2.png)

***

## CommandNodeBuilder

### Java文件

![javadocs](https://i.gyazo.com/0b74da6bb38f5f06aa13801d6e9e03b3.png)

### 演示如下

#### 頭顱指令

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

``java
CommandNode skullCommand = new CommandNodeBuilder("skull")
                .description("get the skull item")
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

![javadocs2](https://i.gyazo.com/f576d8143ea6f3c135c8c83e986bd2f5.png)

### 演示如下


