# yzsind/mydb

⭐ 271 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/yzsind/mydb) · 个人维护 · 中文 README

**给需要 HTAP 与 AI 检索场景的 MySQL 兼容数据库**

以 Rust 编写的通用数据库，面向 HTAP 混合负载、AI agent 与 MySQL 兼容三个目标。同一份数据上同时支持事务读写与分析查询，内置全文与向量检索（RRF 混合检索、HNSW/IVF）、SQL 内外部模型调用，以及 REST 与 MCP 接口供 agent 直连。应用可直接复用 MySQL 客户端与 JDBC 驱动；通过 Zone Maps 减少手工索引需求。提供预编译包、systemd 安装脚本与 Docker 镜像；源码构建需 Rust 1.95+ 等工具链。README 标注 1.0.7 为公开预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一数据集上的 HTAP：事务读写与分析查询并行执行，自动 Zone Maps 免手工索引
- 原生向量与全文检索、RRF 混合检索，SQL 内直接调用外部模型
- REST SQL API 与 MCP Server，agent 可通过 SQL 之外的通道访问同一引擎
- 复用 MySQL 客户端/JDBC 驱动与 ROW/FULL binlog 集成

## 适用场景

- 事务和分析混合的业务系统，想用一份数据同时跑 OLTP 与 OLAP
- 让 AI agent 通过 MCP 或 REST 直接查询和检索业务数据
- 在现有 MySQL 客户端生态下引入向量检索与 RAG 工作流

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: MyDB is a general-purpose database built in Rust for **HTAP (hybrid
> L24: Applications can reuse MySQL clients and drivers, while native REST and MCP
> L34: |**Built for AI agents**|Native vectors, RRF hybrid retrieval, SQL model calls, and REST/MCP access connect agents 

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/mydb 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 0 --> 296
    line [19, 53, 68, 80, 85, 95, 100, 106, 194, 241, 251, 253, 255, 260, 261, 266, 268, 270, 271]
```

2026-11-18 19 → 2026-12-09 271（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9e4349488cec` · [字段定义](../../DATASET.md)*
