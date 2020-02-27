## 使用映射物件保存文件

每個 映射物件 都可使用 save() 或者 reload() 用來保存或重載文件。

**注意，創建一個新的映射物件可能無法運作。**

```java
public class TestFunction extends JavaPlugin {

    private Config cf;
    private YamlManager manager;

    @Override
    public void onEnable() {
        ConfigFactory factory = HyperNiteMC.getApi().getFactory().getConfigFactory(this); 
        manager = factory.register(Config.class).dump(); // register the config object
        cf = manager.getConfig(Config.class); // get the instance of config class
    }


    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length < 1) return false;
        switch (args[0].toLowerCase()) {
            case "change":
                ItemStack stack = new ItemStack(Material.STONE);
                stack.setAmount(10);
                ItemMeta meta = stack.getItemMeta();
                if (meta != null) {
                    meta.setDisplayName("changed");
                    meta.setLore(List.of("one changed", "two changed", "three changed"));
                    stack.setItemMeta(meta);
                }
                cf.stacks.put("two", stack);
                cf.name = "hey man";
                cf.color = ChatColor.RED;
                cf.age = 20;
                cf.weight = 99.4;
                cf.save();
                sender.sendMessage("Something edited!!");
                return true;
            case "reload":
                manager.reload(Config.class);
                cf = manager.getConfig(Config.class);
                sender.sendMessage("reloaded");
                sender.sendMessage("latest config.class is " + cf.toString());
                return true;
            default:
                return false;
        }
    }
}

```

結果

![result](https://i.gyazo.com/c9263c4ca6965e21b88d07f546841487.gif)

## 重載

```java
manager.reload(Config.class); // 重載文件
```
