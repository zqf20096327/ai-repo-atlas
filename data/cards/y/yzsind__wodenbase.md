# yzsind/wodenbase

⭐ 405 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 AI agents 的 MySQL 兼容 HTAP 数据库**

用 Rust 编写的通用数据库，面向 HTAP 混合负载、AI agents 与 MySQL 兼容三个目标。在同一份数据上同时处理事务读写与分析查询，内置全文与向量检索、RRF 混合检索及 SQL 外部模型调用，并通过 REST 与 MCP 接口让 agents 直接访问引擎。应用可复用 MySQL 客户端与 JDBC 驱动，支持 ROW/FULL binlog。提供 macOS/Linux/Windows 安装包、systemd 安装脚本与 Docker 镜像；源码构建需 Rust 1.95.0、C/C++ 工具链、Perl 与 MySQL 8.0 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MySQL 兼容协议与 binlog 集成，可复用 MySQL 客户端与 JDBC 驱动
- 原生向量检索、RRF 混合检索与 SQL 模型调用，REST/MCP 接口供 agents 访问
- 自动 Zone Maps 免手动建索引，支持在线 schema 变更与可直接查询的备份
- 提供二进制包、systemd 安装脚本与 Docker 部署方式

## 适用场景

- 为 AI agent 提供同时支持事务、分析查询与向量检索的数据库
- 在单引擎上混合运行 OLTP 与 OLAP 工作负载
- 用现有 MySQL 客户端和驱动接入新数据库
- 通过 MCP 接口把业务数据直接暴露给 agent

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: wodenbase is a general-purpose database built in Rust for **HTAP (hybrid
> L34: |**Built for AI agents**|Native vectors, RRF hybrid retrieval, SQL model calls, and REST/MCP access connect agents 
> L20: with analytical queries over the same business data. Native full-text and

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 259 --> 418
    line [272, 274, 276, 405]
```

2026-12-10 272 → 2026-12-16 405（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `eb1d079faaf3` · [字段定义](../../DATASET.md)*
