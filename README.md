# BusTub 数据库系统工程实践

基于 CMU BusTub 教学框架完成的数据库系统工程实践，覆盖缓冲池、并发 B+Tree
和查询执行。项目重点不是补全接口本身，而是维护页面与执行状态的不变量，处理并发和资源生命周期，并建立可验证的测试与性能基线。

> 学术诚信说明：本仓库不包含课程项目源码、测试源码、提交包、Gradescope 原始日志或可直接复用的解决方案。BusTub
> 项目及课程材料归其原作者所有，详情见 [CMU BusTub 官方仓库](https://github.com/cmu-db/bustub)。

## 完成内容


|模块|完成内容|
|-|-|
|Buffer Pool|ARC 页面替换、异步磁盘调度、RAII Page Guard、并发 Buffer Pool Manager|
|B+Tree|查找、插入、删除、分裂与合并、tombstone、范围迭代、并发访问|
|Query Execution|扫描、增删改、索引扫描、聚合、连接、外部排序、窗口函数和优化规则|
|工程验证|GoogleTest、SQLLogicTest、ASan、TSan、格式检查、静态检查、Gradescope 和 benchmark|

## 结果摘要


|阶段|验证结果|性能结果|
|-|-|-|
|P1 Buffer Pool|ARC 3/3、Page Guard 2/2、Buffer Pool Manager 7/7|综合 QPS 4928.58617|
|P2 B+Tree|功能、删除、tombstone、规模与并发测试通过；Gradescope 通过|Total QPS 111268.95，排名 45|
|P3 Query Execution|必做 SQLLogicTest 19/19；P1/P2 回归 18/18|排名 43；Q2/Q3 完成，Q1 超时|

排名未换算为百分位，因为没有记录排行榜总人数。

## 项目案例

- [系统架构](docs/architecture.md)：三个阶段如何组成页面、索引和查询执行链路
- [P1：Buffer Pool](docs/buffer-pool.md)：页面缓存、I/O 调度、资源生命周期与死锁定位
- [P2：并发 B+Tree](docs/b-plus-tree.md)：页面化索引、结构调整、延迟删除与并发访问
- [P3：Query Execution](docs/query-execution.md)：批式执行、连接、外排与窗口计算
- [测试与 Benchmark](docs/testing-and-benchmark.md)：验证范围、成绩数据和结果边界
- [踩坑记录](docs/lessons-learned.md)：贯穿三个阶段的工程问题与改进方法

## 技术关键词

C++ · DBMS · Buffer Pool · ARC · RAII · B+Tree · Concurrency Control · Query
Execution · External Merge Sort · Grace Hash Join · GoogleTest · SQLLogicTest ·
ASan · TSan

