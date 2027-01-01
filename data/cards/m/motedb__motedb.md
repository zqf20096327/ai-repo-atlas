# motedb/motedb

⭐ 53 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/motedb/motedb) · [官网](https://motedb.github.io) · 组织维护

**面向具身智能与机器人的嵌入式多模态数据库**

以单个嵌入式库形式提供的 Rust 列式存储引擎，带 ACID 事务、MVCC 快照隔离与 WAL 崩溃恢复，在 SQL 表面同时提供向量检索（DiskANN）、BM25 全文检索、3D 空间索引与时序能力，并支持 RRF 混合检索、ASOF JOIN、episode 轨迹模型与数据集快照。提供 Rust/Python/Node/Go 多语言 SDK 与 MCAP 机器人数据导入 CLI。当前处于 pre-1.0：存储引擎与 Rust API 稳定，SQL 表面与多语言 FFI 仍在演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一嵌入式库内提供向量、全文、空间、时序多模态索引
- RRF 一条 SQL 完成 BM25⊕向量混合检索
- MCAP 机器人录数据一键导入为按 topic 分表并支持去重续传
- Rust/Python/Node/Go 四语言绑定，含 arm64/边缘目标 CI

## 适用场景

- 为机器人数据记录与检索建立本地嵌入式存储
- 在边缘设备上运行低内存的多模态数据查询
- 对抓取失败等日志做向量与全文混合检索
- 将传感器帧与关节状态按时间戳对齐分析

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: **AI-native embedded multimodal database for embodied intelligence.**
> L4: Columnar storage engine with ACID transactions, vector search, full-text search, and spatial indexing — in a single 

## 星数曲线

```mermaid
xychart-beta
    title "motedb/motedb 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-12-02 52 → 2027-01-01 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a0c1edc28bfb` · [字段定义](../../DATASET.md)*
