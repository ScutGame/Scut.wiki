
此章节介绍如何定义服务端的Action行为操作

Action层是接收客户端消息分发处理单元，每个Action处理单元处理指定的业务逻辑行为，以ActionId分发到指定的Action处理单元；每个Action处理单元都是GameStruct类的子类。

[TOC]

## GameStruct类介绍

### 1. 如何获得客户端的数据

在GameStruct类中提供`ActionGetter`基类来获取客户端的数据；

* 使用Scut的默认通讯协议，以`ActionGetter`的子类HttpGetter对象获得Get参数格式的数据；
* 使用自定义通讯协议，需要继承`ActionGetter`类实现其中的方法来获取客户端的数据；
* WebSocket通讯协议，获取也是使用HttpGetter对象；


### 2. 如何较验客户端数据

在GameStruct类中的ReadUrlElement方法处理较验逻辑，较验失败返回错误码和错误信息；在自己的Action子类中可以重载GetUrlElement（验证参数是否存在）和ValidateElement方法实现自己的逻辑验证。


### 3. 如何处理客户端的数据

在GameStruct类中提供DoAction方法处理数据，其中提供了三个可重载的方法：

* CheckAction：可以处理些已登录的身份检查判断等
* TakeAction：需要业务上实现处理逻辑
* TakeActionAffter：处理完成后可以触发些事件处理


### 4. 如何将处理后的数据返回给客户端

Action处理单元的结果基本上是对象类型的数据，在GameStruct类的WriteResponse方法处理输出数据；

* 使用Scut默认通讯协议，需要将对象的属性逐一增加到`DataStruct`对象的队列；提供int,string,bool,byte,byte[]等类型加入队列，详细查询API；
* 使用自定义通讯协议，需要继承BinaryAction类重载BuildResponsePack方法；
* WebSocket通讯协议，需要重载BuildJsonPack方法；


> **小提示：**

> - 使用自定的通讯协议，中间件扩展方法可以通过重载GetUrlElement和WriteResponse方法；
> - 如果不想要将数据返回结客户端，设置IsNotRespond属性为True；


 
 