# yzsind/mydb

⭐ 266 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/yzsind/mydb) · 个人维护 · 中文 README

**为 HTAP 与 AI agent 提供原生向量检索的 MySQL 兼容数据库**

用 Rust 编写的通用数据库，面向混合事务/分析处理（HTAP）、AI agent 与 MySQL 兼容三类目标；同一份数据上同时处理事务读写与分析查询，内置全文与向量检索（HNSW/IVF）、SQL 内外部模型调用（AI_GENERATE/AI_EMBED）、REST SQL 与 MCP 接口。默认 Zone Maps 自动摘要减少全表扫描。1.0.4 为公开预览版，定位为功能验证与受控环境评估；提供 macOS/Linux/Windows 预编译包、源码构建与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生向量与混合检索、SQL 模型调用、REST/MCP 接口对接 agent 数据流
- 自动 Zone Maps：无需为每个过滤模式手工建索引即可跳过不匹配数据块
- 复用 MySQL 客户端/JDBC 驱动，支持 ROW/FULL binlog 集成
- 预编译包、源码构建、Docker Hub 镜像三种获取方式

## 适用场景

- 为 AI agent 提供业务数据的事务写入、向量检索与持久记忆
- 在同一数据集上混合运行 OLTP 与分析查询
- 复用现有 MySQL 客户端与驱动接入新引擎
- 通过 MCP Server 让 agent 直接发现库表、执行参数化 SQL

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L13: MyDB is a general-purpose database built in Rust for **HTAP (hybrid
> L30: |**Built for AI agents**|Native vectors, hybrid retrieval, SQL model calls, and REST/MCP access connect agents with
> L259: An agent's data needs change with every task: add a column, build an index, write embeddings, then join retrieval 

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/mydb 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 290
    line [19, 53, 68, 80, 85, 95, 100, 106, 194, 241, 251, 253, 255, 260, 261, 266]
```

2026-11-18 19 → 2026-12-05 266（+247）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5f87724f396f` · [字段定义](../../DATASET.md)*
