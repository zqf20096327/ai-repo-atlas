# yzsind/mydb

⭐ 268 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/yzsind/mydb) · 个人维护 · 中文 README

**MySQL 兼容的 HTAP 数据库，为 AI agent 提供原生检索**

用 Rust 编写的通用数据库，面向 HTAP（事务与分析混合负载）与 AI agent 场景，兼容 MySQL 客户端与 JDBC 驱动。通过 SQL 提供原生全文与向量检索（HNSW/IVF）、RRF 混合检索与外部模型调用，并提供 REST SQL 与 MCP 接口供 agent 直接访问。具备自动 Zone Maps、在线 schema 变更、可查询备份、WAL 复制与 binlog 集成。当前版本 1.0.6 为公开预览，README 提供自测的性能数据与测试范围说明。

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

- 原生向量/全文检索与 RRF 混合检索，通过 SQL 调用外部模型
- 可选 MCP Server 与 REST SQL 接口，供 agent 发现库表、执行参数化 SQL
- MySQL 兼容：复用 MySQL 客户端、JDBC 驱动与 ROW/FULL binlog
- 自动 Zone Maps 免建索引、在线 DDL、可查询备份

## 适用场景

- 同一份业务数据上混合运行事务读写与分析查询
- 为 AI agent 提供向量检索与业务数据的统一 SQL 访问入口
- 复用现有 MySQL 客户端与驱动接入新数据库
- 通过 MCP 让 agent 自动发现 schema 并执行查询

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L13: MyDB is a general-purpose database built in Rust for **HTAP (hybrid
> L30: |**Built for AI agents**|Native vectors, RRF hybrid retrieval, SQL model calls, and REST/MCP access connect agents 
> L259: The optional MCP Server gives agents native tools to discover

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/mydb 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 292
    line [19, 53, 68, 80, 85, 95, 100, 106, 194, 241, 251, 253, 255, 260, 261, 266, 268]
```

2026-11-18 19 → 2026-12-06 268（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c49aa0082c27` · [字段定义](../../DATASET.md)*
