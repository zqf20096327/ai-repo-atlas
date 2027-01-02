# CGCL-codes/AsymANN

⭐ 8 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CGCL-codes/AsymANN) · 组织维护

**面向科研的十亿级 SSD 向量图索引并发搜索与在线更新系统**

发表于 USENIX FAST '27 的研究系统，在 NVMe SSD 上实现图式近似最近邻搜索与在线更新的并发执行。核心机制为非对称拓扑维护协议（ATMP）：前向边立即持久化，反向边缓存在内存 WarmGraph 中批量合并刷盘，避免随机写放大阻塞搜索 I/O；WarmSearch 提供零磁盘 I/O 的预搜索加速。支持写前恢复日志的崩溃恢复。使用 C++ 构建，需 Linux 环境、io_uring（可回退 Linux AIO），数据集需自行下载准备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 非对称拓扑维护：前向边即时持久化、反向边经 WarmGraph 批量刷盘
- 并发更新下 P50/P90/P99 查询延迟约 1.4/2/3 ms（SIFT100M）
- 支持 WarmGraph 顺序写前日志的崩溃恢复
- 提供 SIFT100M/SIFT1B/DEEP100M/LAION 实验脚本与配置变量

## 适用场景

- 在 SSD 上构建并在线更新十亿级向量图索引
- 复现论文中的并发插入-搜索实验
- 研究图索引的崩溃恢复机制

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L18: **AsymANN** is a research system for **concurrent graph-based approximate nearest-neighbor (ANN) search and online 
> L22: - **Asymmetric Topology Maintenance**: Forward edges are persisted to disk immediately, while reverse edges are buf

## 星数曲线

```mermaid
xychart-beta
    title "CGCL-codes/AsymANN 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 7, 8, 8]
```

2026-12-18 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ffa74a4f5560` · [字段定义](../../DATASET.md)*
