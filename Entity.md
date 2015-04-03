此章节介绍如何设计服务端的实体Entity结构

# 目的与用途

实体是游戏中基本的存储单元，它可以通过Protobuf序列化的方式存储在Redis库中；还可以通过实体定义的Schema信息生成数据库的表结构，并且保存到数据库中。

**实体主要划分成四类**：

* 玩家私有结构
* 玩家共享结构
* 配置数值结构
* 日志类型结构


# 实体Schema架构信息

使用如下定制属性提供实体Schema架构信息，如下属性：

* **EntityTable**：提供数据库连接串，表名，索引，以及存储方式和Cache结构类型等信息，只能放在类定义上面，只能存在一个；
* **EntityField**：提供数据库表的字段，主键，字段类型，长度，唯一键和定义对象序列化方式，只能放在成员属性上面，只能存在一个； 
* **EntityFieldExtend**：定义实体的字段是可以被子类继承的，只能放在成员属性上面，只能存在一个；



## EntityTable属性

### 构造函数参数：

* **connectKey**：数据库连接串配置键值，读取Config配置文件中connectionStrings节点的name值；

* **tableName**：映射数据库中的表名， 为空时取类名作为表名；

* **periodTime**：配置数据加载到缓存中过期时间多久，0表示不过期，单位秒；

* **personalName**：指定玩家ID在数据库表中定义的字段名，默认是UserId，不区别大小写，配合定义BaseEntity类型的实体使用；

* **accessLevel**：指定实体的访问级别，设置为只读时缓存修改不会自动更新到数据库或Redis中，ReadOnly是给策划配置类型的数值；

* **cacheType**：指定使用的缓存结构类型，分为单个实体方式存储，字典方式存储（使用GetIdentity方法作为字典的Key），队列方式存储（在聊天模型中使用）；

* **isStoreInDb**：这个在6.7.9.6以上已经不在使用；


### 扩展成员属性：

使用"成员属性名="设置值

* **IncreaseStartNo**：设置自增方式的主键的起始编号，此编号不同于数据库中的自增编号；

* **IsExpired**：设置实体是否会过期的，配合periodTime使用；

* **StorageType**：设置缓存的数据从Redis或数据库加载方式，以及是否可以同步到Redis或数据库，使用 '|'或运算符号可以配置多个；

* **Capacity**：指定从数据库加载数据的数量，同数据库中的Top语句；

* **Condition**：指定从数据库加载数据的过滤条件，同数据库中的where语句；

* **OrderColumn**：指定从数据库加载数据的排序方式，同数据库中的orderby语句；

* **TableNameFormat**：自定表生成规则，在游戏中针对游戏日志以年月方式归档存储使用;

* **Indexs**: 提供创建数据库表的索引配置，允许创建多组索引，其中字符串可以使用','来设置复合索引字段；

* **示例**：

 (1) 创建一个UserId的索引和以多列"Col1,Col2"组合的索引;
```Csharp
[EntityTable(AccessLevel.WriteOnly, DbCofingKeys.LogKey, Indexs=new[] { "UserID",  "Col1,Col2"})]
public class MyEntityLog : LogEntity
{
    [EntityField(true, IsIdentity = true)]
    public long LogId { get; set; }

    [EntityField]
    public int UserID { get; set; }
    
    [EntityField]
    public int Col1 { get; set; }
    
    [EntityField]
    public int Col2 { get; set; }
}
```

 (2) 创建日志表，"Log_"是固定字符，“$date[yyyyMMdd]"是日期表达式，"{0}"是Model的名称，如果一年中的第几周表示"$week"，如："Log_$date[yyyyMM]$week_{0}";
```Csharp
[EntityTable(AccessLevel.WriteOnly, DbCofingKeys.LogKey, TableNameFormat="Log_$date[yyyyMMdd]_{0}")]
public class MyEntityLog : LogEntity
{
}
```

 (3) 从数据库取值
```Csharp
[EntityTable(AccessLevel.ReadWrite, DbCofingKeys.DataKey, Capacity=100, Condition="UserId=1380000", OrderColumn="ID DESC", StorageType=StorageType.ReadWriteDB ")]
public class MyEntityData : BaseEntity
{
}
```


## EntityField自定属性类

* **成员说明**：

