此章节介绍如何设计服务端的实体Entity结构

# 目的与用途

实体是游戏中基本的存储单元，它可以通过Protobuf序列化的方式存储在Redis库中；还可以通过实体定义的Schema信息生成数据库的表结构，并且保存到数据库中。

**实体主要划分成四类**：

* 玩家私有结构
* 玩家共享结构
* 配置数值结构
* 日志类型结构


# 实体Schema架构信息

提供自定属性EntityTable定义实体对象信息，EntityField定义实体属性字段的信息；

## EntityTable自定属性类

* **成员说明**：

* **TableNameFormat**：自定表生成规则，在游戏中针对游戏日志以年月方式归档存储使用; 示例：

```Csharp
//"Log_"是固定字符，“$date[yyyyMMdd]"是日期表达式，"{0}"是Model的名称；
//还有一年中的第几周表示"$week"，如：Log_$date[yyyyMM]$week_{0}
[EntityTable(TableNameFormat="Log_$date[yyyyMMdd]_{0}")]
```

* **Indexs**: 提供创建数据库表的索引配置，允许创建多组索引；示例：

```Csharp
//创建一个UserId的索引和以多列"Col1,Col2"组合的索引
[EntityTable(Indexs=new[] { "UserID",  "Col1,Col2"})]
```




## EntityField自定属性类

* **成员说明**：

