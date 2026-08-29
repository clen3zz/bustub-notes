# 系统架构

本项目完成了从磁盘页面管理、索引访问到查询执行的三层核心能力。

```mermaid
flowchart TB
    SQL[SQL / Plan] --> EX[Query Executors]
    EX --> IDX[B+Tree Index]
    EX --> TABLE[Table Storage]
    IDX --> BPM[Buffer Pool Manager]
    TABLE --> BPM
    BPM --> ARC[ARC Replacer]
    BPM --> GUARD[Page Guard]
    BPM --> SCHED[Disk Scheduler]
    SCHED --> DISK[Disk Manager]
```

## 我完成的链路

1. Buffer Pool 在固定内存预算下加载、缓存、刷回和驱逐页面。
2. B+Tree 在页面之上提供点查、范围扫描、插入、删除和并发访问。
3. Query Executor 根据计划树读取表和索引，执行聚合、连接、排序与窗口计算。
4. 测试体系分别验证功能、边界、并发、内存安全、静态质量和性能。

## 核心工程约束

- 页面身份、内存帧和索引记录必须保持正确映射。
- 页面锁、pin、dirty 状态和对象生命周期必须同步变化。
- 跨页面结构修改需要保持树结构和并发访问的一致性。
- 批式执行中的 tuple、RID、schema 和游标必须正确对齐。
- 正确性结果之外，还要验证临时页清理、磁盘 I/O 和重复执行行为。

