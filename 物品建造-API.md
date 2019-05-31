## Java文件

![javadocs](https://i.gyazo.com/3f9c1eb9246435ad8c0e69dcade64701.png)

## 一般演示

如下所示。

```java
this.diamondSword = new ItemStackBuilder(Material.DIAMOND_SWORD)
                .lore("&e這是敘述第一行")
                .lore("&e這是敘述第二行")
                .displayName("&b我的鑽石劍")
                .onClick(e-> e.getWhoClicked().sendMessage("你點擊了鑽石劍!"))
                .onInteract(e->{
                    if (e.getAction() == Action.RIGHT_CLICK_BLOCK || e.getAction() == Action.RIGHT_CLICK_AIR) return;
                    e.getPlayer().sendMessage("你左鍵了鑽石劍!");
                }).build();
```

如圖所得。

![show](https://cdn.discordapp.com/attachments/195774113141227520/583952181221392385/unknown.png)

![show-click](https://gyazo.com/0c0b56e6706378ba01fe1f4fd55ce3aa.gif)

## 頭顱物品演示

如下所示。

```java
ItemStack skull = new ItemStackBuilder(Material.PLAYER_HEAD)
                .displayName(ChatColor.GOLD+player.getName())
                .lore(ChatColor.AQUA+player.getName()+"的頭！！")
                .head(player.getUniqueId())
                .build();
```

如圖所得。

![show](https://cdn.discordapp.com/attachments/195774113141227520/583956673035632659/unknown.png)






