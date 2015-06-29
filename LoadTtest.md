
# Scut引擎Http服务器负载测试

服务器采用低配置，为避免瓶颈在客户测试机，客户测试机采用高配置。

## 服务器

虚拟机配置如下：

* CPU: 4核
* 内存：2G
* 系统：Windows Server 2008 r2


## 测试机

客户机配置如下:

* CPU: 8核
* 内存：8G
* 工具：VS2013

## 测试方式

使用单台客户机，用户数并发100，无思考时间的方式压测。


# 测试报告

1. 服务器CPU占用范围20-50%;
2. 负载测试TPS达到1213/s，平均响应时间6.8ms，实体服务器上TPS还会有提升;
3. 单服在线人数可支撑5-10万人；

注：由于单台客户机瓶颈，服务器CPU未跑满。


## 测试效果图

* 服务器CPU占用：

 ![Server cpu](https://github.com/ScutGame/Scut/wiki/Images/test_server_cpu.jpg)

* 负载TPS：

  ![TPS](https://github.com/ScutGame/Scut/wiki/Images/test_tps.jpg)

  ![TPS View](https://github.com/ScutGame/Scut/wiki/Images/test_tps_view.jpg)


