## Java 文件

![javadocs](https://i.gyazo.com/5873f81e5cf205cb8360e08c2cd0a562.png)

## 演示

由於大多方法為 ComponentBuilder 的簡化版本，因此本文章只重點介紹 可運行文字 的功能。

可運行文字不能永久註冊，因此你只能附帶時間限制或點擊次數限制來註冊。

### 一般可運行文字

一般的可運行文字自動設置時間限制為十分鐘，這基本上對於一般場合來說足夠使用。

如下所示

```java
BaseComponent[] bases = new MessageBuilder("&e[ 點我把你踢走 ]")
                .hoverText("&d點我來踢你走")
                .run(player -> player.kickPlayer("你因為點擊了文字而被踢走~"))
                .build();
```

如圖所見

![show](https://gyazo.com/7eaff2b9573ba163558010d7975a530d.gif)

### 含時間限制的可運行文字

如下所示

```java
BaseComponent[] bases = new MessageBuilder("&e[ 點我來告訴你一個秘密 ]")
                .hoverText("&d3秒後過期")
                .run(3,player -> player.sendMessage("§a你媽是女人"))
                .build();
```

如圖所見

![show2](https://gyazo.com/400bbd9651a3f2e4eedc4cefac85d313.gif)


### 含點擊次數限制的可運行文字

如下所示

```java
BaseComponent[] bases = new MessageBuilder("&e[ 點我來告訴你一個秘密 ]")
                            .hoverText("&d點擊三次後過期")
                            .runClicks(3,p -> p.sendMessage("你媽是女人"))
                            .build();
```

如圖所見

![show3](https://gyazo.com/b1c249d73cff7d332484a2dde86c9a4e.gif)