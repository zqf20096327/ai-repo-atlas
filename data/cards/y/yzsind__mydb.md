# yzsind/mydb

⭐ 270 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yzsind/mydb) · 个人维护 · 中文 README

**面向 HTAP 与 AI agent 的 MySQL 兼容数据库**

用 Rust 编写的通用数据库，面向混合事务/分析处理（HTAP）、AI agent 与 MySQL 兼容三类目标。同一数据集上同时承载事务读写与分析查询，内置全文与向量检索（HNSW/IVF、RRF 混合检索）、SQL 内外部模型调用、属性图与事务性 GraphRAG。提供 REST SQL 与 MCP 接口供 agent 直接访问，可复用 MySQL 客户端与 JDBC 驱动，并支持 ROW/FULL binlog 集成。默认启用自动 Zone Maps，无需手工建索引；当前 1.0.7 为公开预览版，用于功能验证与受控环境评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生向量检索与 RRF 混合检索，通过 SQL 调用外部模型
- 可选 REST SQL API 与 MCP Server，agent 可直接发现库表、执行参数化 SQL
- 自动 Zone Maps 免手工索引，支持在线 DDL 与可直接查询的备份
- 复用 MySQL 客户端/驱动，支持 ROW/FULL binlog 集成

## 适用场景

- 为 AI agent 提供带向量检索与模型调用能力的数据存储
- 在单一数据库上同时运行业务事务与分析查询
- 用现有 MySQL 客户端和应用无缝接入新引擎

## 场景标签

`知识图谱` `RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L30: |**Built for AI agents**|Native vectors, RRF hybrid retrieval, SQL model calls, and REST/MCP access connect agents 
> L259: The optional MCP Server gives agents native tools to discover

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/mydb 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 295
    line [19, 53, 68, 80, 85, 95, 100, 106, 194, 241, 251, 253, 255, 260, 261, 266, 268, 270, 270]
```

2026-11-18 19 → 2026-12-08 270（+251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d4dd9d9bf5d0` · [字段定义](../../DATASET.md)*
