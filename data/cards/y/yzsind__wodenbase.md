# yzsind/wodenbase

⭐ 461 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 AI agent 的 MySQL 兼容 HTAP 数据库，内置向量与图检索**

用 Rust 编写的通用数据库，面向 HTAP（混合事务/分析处理）与 AI agent 场景，兼容 MySQL 语法与协议，并提供 sequences、RETURNING、部分索引等 PostgreSQL 风格特性。核心机制包括自动 Zone Maps 免手工索引、并行与向量化执行、原生向量与属性图存储、RRF 混合检索、SQL 模型调用，以及 REST/MCP 接入。提供 macOS/Linux/Windows 预编译包、Docker 镜像、systemd/Windows 服务安装与源码构建路径。性能数据与 12,000+ 回归测试、fuzz 测试结果在 README 中给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生向量与属性图存储检索，支持 RRF 混合检索与 SQL 模型调用
- 兼容 MySQL 协议与 JDBC 驱动，支持 ROW/FULL binlog 集成
- 自动 Zone Maps 在无手工索引时跳过不匹配数据块
- REST SQL API 与 MCP Server（表发现、schema 检查、SQL 执行、会话管理）

## 适用场景

- 为 AI agent 提供同时承载业务数据与向量/图检索的数据库
- 在同一数据集上运行事务与分析混合负载
- 复用现有 MySQL 客户端与 JDBC 驱动替换 MySQL
- 通过 MCP Server 让 agent 发现表结构并执行 SQL

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: wodenbase is a general-purpose database built in Rust for **HTAP (hybrid
> L29: |**Built for AI agents**|Native vectors and property graph storage and retrieval, RRF hybrid retrieval, SQL model c
> L299: NDJSON streaming. The MCP Server adds tools for database and table

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 254 --> 479
    line [272, 274, 276, 405, 421, 461]
```

2026-12-10 272 → 2026-12-18 461（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `054f6f2bcb44` · [字段定义](../../DATASET.md)*
