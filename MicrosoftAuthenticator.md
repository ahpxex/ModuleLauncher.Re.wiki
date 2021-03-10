ModuleLauncher.Re已经封装好相关微软登陆的代码，你只需要通过Microsoft OAuth获取到Authorization Code即可。如果你看不懂以上几句，清先移步[Microsoft Authentication Scheme](https://wiki.vg/ZH:Microsoft_Authentication_Scheme)，以对Microsoft Authentication Scheme做一个初步了解。

# 初始化MicrosoftAuthenticator对象

MicrosoftAuthenticator的结构很简单，它只有两个方法和一个属性。其中MicrosoftAuthorizationCode属性需要通过Microsoft OAuth来获取，详情请参阅[Microsoft Authentication Scheme](https://wiki.vg/ZH:Microsoft_Authentication_Scheme)。

```
MicrosoftAuthenticator microsoftAuthenticator = new MicrosoftAuthenticator();
microsoftAuthenticator.MicrosoftAuthorizationCode = "";
```

# Authenticate

此方法的返回值与其它几个验证器的AuthenticateResult对象相同，有且仅有异步实现。

```c#
AuthenticateResult result = await microsoftAuthenticator.Authenticate();
```

# CheckHaveMinecraft

此方法的返回值是一个bool，如果该账号有Minecraft则返回true。

```c#
bool hasMinecraft = await microsoftAuthenticator.CheckHaveMinecraft(result.AccessToken);
```

注意：此方法的参数accessToken需要的是MicrosoftAuthenticator获取的。