## Java文件

![javadocs](https://i.gyazo.com/3ba8ca770e81c3cb7d6917a0eaffddd3.png)

## 演示

### 演示1

如下所示。

```java
ItemStack apple = new ItemStack(Material.APPLE);
ItemStack diamond = new ItemStack(Material.DIAMOND);
ItemStack gold = new ItemStack(Material.GOLD_INGOT);
ItemStack redPlane = new ItemStack(Material.RED_STAINED_GLASS_PANE);
Inventory inventory = new InventoryBuilder(5,"&e測試背包") //5行界面
       .center(gold) //中央位置
       .item(3,InventoryBuilder.CENTER,gold) //跟 center(物品) 一樣
       .item(2,InventoryBuilder.CENTER,apple) // 放在第二行中央位置
       .item(4,InventoryBuilder.CENTER,diamond) // 放在第四行中央位置
       .ring(redPlane) //環狀圍繞界面, 界面必須最少要有三行
       .build();
```

如圖所得。

![show](https://i.gyazo.com/92dd9e1aaa376d06de6940be4ce458a0.png)


### 演示2

如下所示。

```java
ItemStack apple = new ItemStack(Material.APPLE);
ItemStack diamond = new ItemStack(Material.DIAMOND);
ItemStack gold = new ItemStack(Material.GOLD_INGOT);
Inventory inventory = new InventoryBuilder(5,"&e測試背包") //5行界面
        .center(gold) //中央位置
        .fillRow(1,apple) //填滿第一行物品
        .fillRow(5,diamond) //填滿第五行物品
        .build();
```

如圖所得。

![demo2](https://i.gyazo.com/b78a44ef11b24e50fe86eaa25e48cc0a.png)