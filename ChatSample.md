此章节介绍Chat聊天室示例--WebSocket & Cocos2d-JS

Chat是介绍如何使用WebSocket通讯协议作为服务端运行的示例，使用Cocos2d-JS作为客户端；可以从Github或OsChina上下载最新Sample。


## 服务端

使用6.7.9.6版本的Scut类库，聊天功能使用聊天中间件来快速创建服务；玩家的数据只存放在内存中不作持久化。


## 客户端

使用Cocos2d-JS开发客户端，新创建一个"Cocos2d JavaScript Project"项目，选择从现有的资源导入创建项目；如下：

![Chat cocos js](Images/CocosJSChat.png)

> 注：
> 项目中"src/scut"目录是官方提供的SDK，在新项目中可以Copy过去使用；
> runtime目录下有win平台运行的客户端已编译的版本；