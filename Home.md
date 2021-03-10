# 欢迎使用ModuleLauncher.Re

欢迎来到这个页面，这里是ModuleLauncher的wiki，你可以在这里了解到如何使用ModuleLauncher.Re来构建一个Minecraft启动器。

为了保证wiki里的大部分内容都能被看懂，我将使用尽量简单的语法来编写示例代码。如果你看不懂大部分的示例代码，建议先去观看[C#入门详解](https://www.youtube.com/playlist?list=PLZX6sKChTg8GQxnABqxYGX2zLs4Hfa4Ca)。

如果你想加深对Minecraft启动的了解，可以阅读[教程/编写启动器](https://minecraft-zh.gamepedia.com/%E6%95%99%E7%A8%8B/%E7%BC%96%E5%86%99%E5%90%AF%E5%8A%A8%E5%99%A8#.E9.A2.9D.E5.A4.96.E7.9A.84json.E6.96.87.E4.BB.B6)。

# 快速开始

要启动Minecraft，首先要构建一个MinecraftLocator对象，这个类包含了启动Minecraft所需的一切。

```c#
MinecraftLocator minecraftLocator = new MinecraftLocator();
minecraftLocator.Location = @"C:\Users\ahpx\AppData\Roaming\.minecraft";
```

然后还需要构建一个Launcher对象，Launcher类的数个属性对应所有需要传入Minecraft启动参数的信息，在此仅构造一个简单的Launcher对象。

```c#
Launcher launcher = new Launcher();
launcher.Locator = minecraftLocator;
```

设置必要的启动信息：

```c#
launcher.Auth = new OfflineAuthenticator("AHpx").Authenticate();
launcher.JavaPath = @"C:\Program Files\Java\jre1.8.0_281\bin\javaw.exe";
```

最后再设置要启动的版本：

```c#
launcher.Launch("1.16.5");
```

就可以启动Minecraft啦！