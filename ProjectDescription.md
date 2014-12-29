此章节介绍如何搭建服务端项目工程


## 新建立项目

Scut的开发环境要在VS2013以上版本

 1. 首先打开VS2013，创建一个“类库”类型的项目；

  ![Project add](Images/image008.png)

 2. 选择Scut最新的Lib类库，将Lib目录和Console目录下的所有文件复制到新创建的类库项目中；

 3. 添加dll引用，切换到VS解决方案管理器中，将所有dll引用到项目中；

 4. 在VS解决方案管理器中，选择项目点击“显示所有文件”，将Script目录与GameServer.exe.config和Nlog.config文件包含到项目中；

 5. 调试项目，右击项目选“属性”，打开“调试”栏选择“启动外部程序”设置为“GameServer.exe”路径，并将工作目录设置成与GameSession.exe文件同级目录；

  ![Project property](Images/image009.png)

 
下面是Scut服务端项目的目录结构：

 ![ScutProject](Images/ServerProject.png)


## 理解目录结构

 1. 第一部分: Script脚本目录

 包括：Model、CsScript、PyScript和LuaScript子级目录；不能有含有其它自定义的目录或文件，自定义的目录或文件是不会被监听的。
 
  * **Model目录：** 所有脚本统一使用的数据实体类目录，它是单独编译的子项目；此目录下的脚本不能调试，因此不要在脚本内写业务处理代码；
  * **CsScript目录：** C#脚本的业务逻辑目录，C#开发者使用，包括以下子目录和文件：
  
     *Action子目录：* 与客户端对接的通讯协议处理接口类，包括：处理请求包，响应封包等方法；

     *Locale子目录：* 本地化的多语言化处理类，如：提示语；

     *MainClass.cs文件：* C#脚本启动入口，包括：程序启动，程序停止，接收请求，打开连接，关闭连接和心跳包接收等方法；
     
     *扩展子目录：* 可以根据需要在CsScript目录下划分子目录，如以功能划分：Chat(聊天)、Plot(副本)、Task(任务)等。

  * **PyScript目录：** Python脚本的业务逻辑目录，Python开发者使用，包括以下子目录和文件：
   
      *Action子目录：* 与客户端对接的通讯协议处理接口类，包括：处理请求包，响应封包等方法；
     
      *Lib子目录：*  Python脚本开发者的类库
     
  * **LuaScript目录：**  Lua脚本的业务逻辑目录，Lua开发者使用；


 2. 第二部分: Scut类库与第三方类库

  包括所有的dll文件，ZyGames名称开头的是Scut的类库，其它的是第三方类库。


 3. 第三部分: GameServer宿主程序与ScutSMS工具

   包括以下文件：

   * **GameServer.exe文件：** 以Console控制台方式运行的宿主程序；
   
   * **GameServer.exe.config文件：** 宿主程序的配置文件，包括：数据库连接配置，Redis连接配置和其它游戏环境配置；
   
   * **Nlog.Config文件：** 第三方错误跟踪Log日志类库的配置文件，包括：输出的目录位置，错误级别输出控制和Log输出的类型控制（输出的类型：文件，控制台，Trace和Azure第三方存日志储等）；

   * **ScutSMS.exe文件：**  Scut提供的工具，可以方便配置游戏的参数和Redis数据的操作；

> *C#开发注意：*
> 类与类之间的交叉引用问题，如：Model目录中的类不能引用CsScript中的类，但CsScript目录下的类可以引用Model中的类。
