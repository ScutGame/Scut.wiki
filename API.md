此章节介绍旧版本升级到新版本API更新或变动说明

## 6.7.9.10 版本变动

### （1）Redis存储结构优化

针对实体存在多个主键时，优化查证效率，需要在Config配置中修改使用的Redis版本号为7，如：

```Xml
    <add key="Redis.ClientVersion" value="7" />
```

与之前的数据不兼容，新的项目可以直接使用;

**旧的项目不需要加这段配置，使用原先的存储结构(版本号为5)即可，若要强制升级需要清空Redis数据**。



## 6.7.9.7 版本变动

### (1) 实体自定属性EntityTable(`IsStoreInDb = false`)调整
 
```Csharp
[EntityTable(CacheType.Entity, DbConfig.Data, IsStoreInDb = false, IsExpired = false)]
public class UserNickName : ShareEntity
{
}
```
修改为：
 
```Csharp
[EntityTable(CacheType.Entity, DbConfig.Data, StorageType = StorageType.ReadWriteRedis, IsExpired = false)]
public class UserNickName : ShareEntity
{
}
```

### (2) BaseUser角色实体类不再继承IUser接口，提供SessionUser类继承承IUser

Action1004类的DoSuccess方法

```Csharp
protected override bool DoSuccess(int userId, out IUser user)
{
    if (gameUser == null ||
        string.IsNullOrEmpty(gameUser.SessionID) ||
        gameUser.IsOnlining)
    {
        gameUser = cacheSet.FindKey(Uid);
    }    

    //...
    GameUser gameUser = cacheSet.FindKey(Uid);
    user = gameUser;
}

```

修改为：
 
```Csharp
protected override bool DoSuccess(int userId, out IUser user)
{
    if (gameUser == null ||
        string.IsNullOrEmpty(gameUser.SessionID) ||
        (Current.User != null && !Current.User.IsOnlining))
    {
        gameUser = cacheSet.FindKey(Uid);
    }
    
    //...
    GameUser gameUser = cacheSet.FindKey(Uid);
    user = new SessionUser(gameUser);
}

```

**GameUser.cs 修改**

```Csharp

public class GameUser : BaseUser
{

    #region extend method
    protected override int GetIdentityId()
    {
        return UserId;
    }

    public override int GetUserId()
    {
        return UserId;
    }

    public override string GetPassportId()
    {
        return Pid;
    }

    public override string GetRetailId()
    {
        return RetailId;
    }

    public override bool IsLock
    {
        get { return Status == UserStatus.Locked; }
    }

    public override string GetNickName()
    {
        return NickName;
    }
    #endregion
}
```

**Action中获取GameUser对象**

```Csharp
  var user = PersonalCacheStruct.Get<GameUser>(UserId.ToString());

```


### (3) IDataSender.Send方法参数调整
 
```Csharp

UserLoginLog userLoginLog = new UserLoginLog();
DataSyncManager.GetDataSender().Send(userLoginLog);

```

修改为：
 
```Csharp

UserLoginLog userLoginLog = new UserLoginLog();
DataSyncManager.GetDataSender().Send(userLoginLog);

//或多条
var logList = new List<UserLoginLog>();
for(int i=0; i< 10; i++)
{
    UserLoginLog userLoginLog = new UserLoginLog();
    logList.Add(userLoginLog);
}
DataSyncManager.GetDataSender().Send(logList.ToArray());

```

### (4) ActionFactory.SendAsyncAction方法参数调整
 
```Csharp
private static void DoNotifyAction(int actionId, List<GameUser> userList, Parameters parameters, Action<int> callback)
{
    ActionFactory.SendAsyncAction(userList, actionId, parameters, result => { });
    if (callback != null)
    {
        callback(actionId);
    }
}
```
或早期的API代码：

```Csharp
public static void SendAsyncAction<T>(List<T> userList, int actionId, Parameters parameters, Action<HttpGet> successHandle)

```


修改为：
 
```Csharp

private static void DoNotifyAction(int actionId, List<GameUser> userList, Parameters parameters, Action<int> callback)
{
    List<SessionUser> sessionUsers = userList.ConvertAll(user => new SessionUser(user));
    ActionFactory.SendAsyncAction(sessionUsers, actionId, parameters, result => { });
    if (callback != null)
    {
        callback(actionId);
    }
}
```

### (5) 登录中间件去掉GameEnvironment.Setting.ProductDesEnKey密钥的加解密


```Csharp
//Action1002
string[] userList = SnsManager.GetRegPassport(_data.DeviceID);
_result = new PassportResult()
{
    PassportID = userList[0],
    Password = CryptoHelper.DES_Decrypt(userList[1], GameEnvironment.Setting.ProductDesEnKey)
};

```

修改为：
 
```Csharp

string[] userList = SnsManager.GetRegPassport(_data.DeviceID);
_result = new PassportResult()
{
    PassportID = userList[0],
    Password = userList[1]
};

```

### (6) 去掉客户请求的UID参数

```Csharp
public override bool TakeAction()
{
    _password = DecodePassword(_password);
    if (SnsManager.ChangePass(Uid, _password) <= 0)
    {
        Tips(Language.Instance.ChangedPasswordError);
        return false;
    }
    return true;
}
```


修改为：
 
```Csharp
public override bool TakeAction()
{
    _password = DecodePassword(_password);
    if (SnsManager.ChangePass(UserId.ToString(), _password) <= 0)
    {
        Tips(Language.Instance.ChangedPasswordError);
        return false;
    }
    return true;
}
```