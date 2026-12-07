# motedb/motedb

⭐ 52 · Rust · MIT · 推送 2026-11-24 · [GitHub](https://github.com/motedb/motedb) · [官网](https://motedb.github.io) · 组织维护

**面向具身智能与机器人的嵌入式多模态 SQL 数据库**

以单个嵌入式库形式提供的列式存储引擎，支持 ACID 事务、向量检索（DiskANN）、全文检索（BM25 倒排索引）、空间索引（3D 八叉树）与混合检索（RRF 融合）。提供 Rust/Python/Node/Go 多语言 SDK，支持 MCAP 机器人数据导入、episode 表与数据集快照、LeRobot 数据集导出，面向具身智能与机器人场景。状态为 pre-1.0：存储引擎与 Rust 嵌入 API 稳定，SQL 面与多语言 FFI 仍在演进。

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

- 单嵌入式库内整合向量/时序/全文/二进制/空间数据，无守护进程
- 一条 SQL 完成 BM25 ⊕ 向量 RRF 混合检索
- MCAP 机器人录数据一键导入（按 topic 建表，_uid 去重支持断点续传）
- Rust/Python/Node/Go 多语言 SDK，Node 提供多平台预编译包

## 适用场景

- 为机器人采集的传感器时序与向量数据提供本地嵌入式存储与检索
- 在边缘/低内存设备上以 edge 配置运行嵌入式数据库
- 对机器人操作数据做帧-状态对齐与轨迹片段检索
- 将机器人 episode 数据导出为 LeRobot 数据集格式

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: **AI-native embedded multimodal database for embodied intelligence.**
> L4: Columnar storage engine with ACID transactions, vector search, full-text search, and spatial indexing — in a single 
> L3: **AI-native embedded multimodal database for embodied intelligence.**

## 星数曲线

```mermaid
xychart-beta
    title "motedb/motedb 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-12-07"]
    y-axis "stars" 48 --> 55
    line [49, 51, 52, 54, 53, 52, 52]
```

2026-11-07 49 → 2026-12-07 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `296f98d47551` · [字段定义](../../DATASET.md)*
