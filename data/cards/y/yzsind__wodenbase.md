# yzsind/wodenbase

⭐ 272 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 HTAP 与 AI agent 的 MySQL 兼容 Rust 数据库**

用 Rust 编写的通用数据库，定位为 HTAP（混合事务/分析处理）与 AI agent 场景，兼容 MySQL 协议，应用可复用 MySQL 客户端与 JDBC 驱动。在同一份数据上支持事务读写与分析查询，内置全文与向量检索、RRF 混合检索、SQL 内外部模型调用，并提供原生 REST 与 MCP 接口供 agent 直接访问。默认开启自动 Zone Maps 免手工索引，支持在线 schema 变更与可直接查询的备份。当前 1.0.8 为公共预览版，历史下载包仍以旧名 MyDB 发布。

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

- MySQL 协议兼容，复用 MySQL 客户端与 JDBC 驱动，支持 ROW/FULL binlog
- 原生向量检索与 RRF 混合检索，SQL 中调用外部模型，提供 REST 与 MCP 接口
- 自动 Zone Maps 替代手工索引，支持并行与向量化扫描
- 提供 Linux systemd 安装脚本与 Docker 部署方式

## 适用场景

- 同一份数据同时跑事务写入和报表分析查询
- 给 AI agent 提供带向量检索和 MCP 接口的业务数据库
- 复用现有 MySQL 客户端和驱动接入新数据库
- 无预建索引场景下对任意过滤列做点查

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: wodenbase is a general-purpose database built in Rust for **HTAP (hybrid
> L34: |**Built for AI agents**|Native vectors, RRF hybrid retrieval, SQL model calls, and REST/MCP access connect agents 
> L21: vector retrieval and external model calls extend these workflows through

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 271 --> 273
    line [272, 272]
```

2026-12-10 272 → 2026-12-11 272（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9ee8a8d62829` · [字段定义](../../DATASET.md)*
