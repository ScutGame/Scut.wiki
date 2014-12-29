此章节介绍服务端项目概览



* Script目录包括Model、CsScript、PyScript和LuaScript子级目录，根据子目录是划分目录编译，不能放自定义的目录。

* Model目录存放是数据实体，它是缓存存储的基本元素，Model里的类是不能被断点调试的，里面尽量不要写业务处理逻辑，它会单独编译成一个DLL程序集。

* CsScript、PyScript和LuaScript是业务脚本目录，可以选择自己熟悉的脚本开发，将脚本文件放到相应的目录下；选择Cs Script开发时，注意类的交叉引用，如Model中的类不能引用CsScript中的类，仅CsScript引用Model中的类。

