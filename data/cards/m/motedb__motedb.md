# motedb/motedb

⭐ 52 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/motedb/motedb) · [官网](https://motedb.github.io) · 组织维护

**面向具身智能与机器人的嵌入式多模态 SQL 数据库**

Rust 编写的嵌入式列式存储数据库，单库内提供 ACID 事务、向量检索（DiskANN）、全文检索（BM25 倒排索引）、空间索引（3D 八叉树）与时序能力。提供 RRF 混合检索、ASOF JOIN、episode 建模、数据集快照与 MCAP 机器人数据导入。支持边缘精简构建与多种内存/磁盘预设。提供 Rust、Python、Node.js、Go 多语言绑定；pre-1.0 阶段，SQL 面与 FFI 仍在演进。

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

- 单嵌入式库内含向量/全文/空间/时序四类索引与 ACID 事务
- RRF 一条 SQL 融合 BM25 与向量检索
- MCAP 机器人录制数据一键导入，按 topic 建表并支持 Python 解码钩子
- Rust/Python/Node.js/Go 多语言 SDK，支持无守护进程嵌入

## 适用场景

- 为机器人项目本地存储和检索多模态传感器数据
- 导入 MCAP 录制后对轨迹与关节状态做 SQL 查询
- 边缘设备上的低内存嵌入式数据管理
- 向量+关键词混合搜索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: **AI-native embedded multimodal database for embodied intelligence.**
> L204: |Vector|DiskANN (Vamana graph)|`ORDER BY col <-> query LIMIT k`|

## 星数曲线

```mermaid
xychart-beta
    title "motedb/motedb 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-20 52 → 2026-12-19 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a1d42101ed11` · [字段定义](../../DATASET.md)*
