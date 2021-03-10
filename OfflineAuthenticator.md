之所以为这个验证器加粗，是因为它是最简单的一个，很适合于刚使用ModuleLauncher.Re的新手入门。

# 初始化OfflineAuthenticator对象

OfflineAuthenticator类只有一个Name属性，也就是玩家的名字。

```c#
OfflineAuthenticator offlineAuthenticator = new OfflineAuthenticator();
offlineAuthenticator.Name = "AHpx";
```

# Authenticate

这个方法返回一个AuthenticateResult对象，此对象的Verified属性永远为true，Error和ErrorMessage永远为null，Uuid和AccessToken是随机生成的。

```c#
AuthenticateResult result = offlineAuthenticator.Authenticate();
```

