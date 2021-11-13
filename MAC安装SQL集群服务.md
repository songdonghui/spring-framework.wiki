spring 链接mysql https://www.jianshu.com/p/685196613960

mysql本地安装：https://blog.csdn.net/baidu_26315231/article/details/88963558

搭建SQL集群：https://blog.csdn.net/qq_21153619/article/details/81529880

多实例集群：https://www.jianshu.com/p/51153e6e6722
多实例主从集群：https://blog.csdn.net/lkr_lkr/article/details/105938257
主从集群：https://www.jianshu.com/p/c4e0741f44ae


MySQL Cluster 集群：https://imysql.cn/node/96 ,https://www.cnblogs.com/shihaiming/p/6084965.html




组建MySQL集群的几种方案
LVS+Keepalived+MySQL（有脑裂问题？但似乎很多人推荐这个）
DRBD+Heartbeat+MySQL（有一台机器空余？Heartbeat切换时间较长？有脑裂问题？）
MySQL Proxy（不够成熟与稳定？使用了Lua？是不是用了他做分表则可以不用更改客户端逻辑？）
MySQL Cluster （社区版不支持INNODB引擎？商用案例不足？）
MySQL + MHA （如果配上异步复制，似乎是不错的选择，又和问题？）
MySQL + MMM （似乎反映有很多问题，未实践过，谁能给个说法）