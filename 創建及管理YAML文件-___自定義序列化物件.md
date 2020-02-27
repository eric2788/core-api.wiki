要創建自定義序列化物件，首先你需要有兩個方法

- public Map<String, Object> serialize(); 
- public static T deserialize(Map<String, Object>); //T 指序列化物件實例

沒有以上兩項，API將無法處理這個序列化物件

然後，你首先需要為你的物件實作 ConfigurationSerializable

```java
public class Rectangle implements ConfigurationSerializable {

    private double area;
    private double perimeter;
    private double length;
    private double width;

    public Rectangle(double length, double width){
        this.length = length;
        this.width = width;
        this.area = length * width;
        this.perimeter = (length + width) * 2;
    }

    public double getArea() {
        return area;
    }

    public double getPerimeter() {
        return perimeter;
    }

    @Override
    public Map<String, Object> serialize() { //序列化
        return Map.of("length", length, "width", width);
    }
    
    public static Rectangle deserialize(Map<String, Object> map){ // 別忘了加static方法！
        double length = (Double)map.get("length");
        double width = (Double)map.get("width");
        return new Rectangle(length, width);
    }

    @Override
    public String toString() {
        return "Rectangle{" +
                "area=" + area +
                ", perimeter=" + perimeter +
                ", length=" + length +
                ", width=" + width +
                '}';
    }
}
```

config class:

```java
@Resource(locate = "config.yml")
public class Config extends Configuration {
    public String name;
    public Rectangle rectangle;
}
```

Here's our Main Class

```java
public class TestFunction extends JavaPlugin {

    private YamlManager manager;
    private Config cf;
    @Override
    public void onEnable() {
        ConfigurationSerialization.registerClass(Rectangle.class);
        ConfigFactory factory = HyperNiteMC.getApi().getFactory().getConfigFactory(this);
        manager = factory.register(Config.class).dump();
        cf = manager.getConfig(Config.class);
        Rectangle rec = cf.rectangle;
        if (rec == null) return;
        getLogger().warning(rec.toString());
    }



    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length < 1) return false;
        switch (args[0].toLowerCase()) {
            case "change":
                cf.name = "rectangle";
                cf.rectangle = new Rectangle(44, 44); // save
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

保存結果(同ConfigDTO)

![result](https://i.gyazo.com/f78fbc626b94310eed2a3844dd05cb31.gif)

## 存取物件結果

![result2](https://media.discordapp.net/attachments/415882741092057088/663386570111320066/unknown.png)
