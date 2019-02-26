## Use Cases

### 创建Cluster
【名称】
创建Cluster

【场景】
who：管理员
where：公司内网
when：搭建了新的kafka集群

【描述】
1. 用户提供cluster name、bootstrap.servers、zookeeper.connect等元信息
2. 系统创建cluster

【价值】
保存和集中管理集群元信息。

【约束和限制】
1. 集群名应只包含字母、数字和点-_，首字符必须是字母，字母全小写。不能有连续的点-_。具有唯一性。
2. bootstrap.servers、zookeeper.connect采用标准的Kafka、Zookeeper配置格式。
3. 应允许添加自定义的元数据信息。

### 查看Cluster

### 修改Cluster

### 创建Topic

### 查看Topic

### 修改Topic

### 创建Consumer Group

### 查看Consumer Group

### 修改Consumer Group

### 增加Topic分区数

### 同一个集群迁移Topic分区

### 同一个集群broker间迁移数据

### 不同集群间迁移Topic

### 创建路由

### 修改路由

### 查看路由

### Cluster信息Api

### Topic信息Api

### Consumer Group Api

### 路由Api

### 查看Cluster监控

### 查看Broker监控

### 查看Topic监控

### 查看Consumer监控
