# P3：Query Execution

## 项目目标

将 Planner 和 Optimizer 生成的计划树执行成符合 schema 和批次协议的 tuple 数据流。

## 我完成了什么

- 实现 SeqScan、Insert、Delete、Update 和 IndexScan。
- 实现简单聚合与分组聚合。
- 实现 Nested Loop Join、Nested Index Join 和 Grace Hash Join。
- 实现基于临时页面的 External Merge Sort 与 Limit。
- 实现 Window Function，并支持同一输入上的多个窗口列。
- 完成部分索引扫描与连接算法的优化规则。
- 修复外部排序产生过多小 run 导致磁盘写入超限的问题。

## 关键工程难点

- 流式执行器需要保存跨批次游标，聚合、排序和窗口函数则需要先建立中间状态。
- tuple、RID 和输出 schema 必须保持相同下标语义。
- Join 需要在多次调用之间保存当前输入和匹配进度。
- 外排正确性不仅包括结果顺序，也包括受限 Buffer Pool 下的 I/O 和临时页生命周期。
- Executor 重复初始化时，旧游标、中间结果和一次性输出状态必须被清理。

## 如何验证

| 检查 | 结果 |
| --- | --- |
| 必做 P3 SQLLogicTest | 19/19 通过 |
| P1/P2 disabled 回归用例 | 18/18 通过 |
| 格式检查 | 通过 |
| P3 静态检查 | 通过 |
| 外排磁盘预算 | 首次超限，修复后通过 |

## 性能结果

| 项目 | 结果 |
| --- | --- |
| Leaderboard Q1 | 120 秒超时，无有效耗时 |
| Leaderboard Q2 | 10 轮均值 4253.800，标准差 111.240 |
| Leaderboard Q3 | 20 轮均值 1387.300，标准差 143.849 |
| 排名 | 43 |

## 当前限制

Q1 超时意味着排行榜性能验证并不完整。汇总数据中的超时占位值不能当作成功执行耗时；当前只把 Q2、Q3 作为有效性能基线。

