# yzsind/wodenbase

⭐ 274 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 HTAP 与 AI Agent 的 MySQL 兼容 Rust 数据库**

用 Rust 编写的通用数据库，当前版本 1.0.9，定位为 HTAP（混合事务/分析处理）与 AI Agent 场景，兼容 MySQL 客户端、JDBC 驱动与 ROW/FULL binlog。内置全文与向量检索、RRF 混合召回、SQL 模型调用，并通过 REST 与 MCP 接口让服务和 Agent 直接访问同一引擎。运维机制包括默认开启的自动 Zone Maps、在线 schema 变更、可直接查询的备份。提供 macOS/Linux/Windows 二进制包、Linux systemd 安装脚本、Docker 镜像与源码构建路径。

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

- 原生向量检索与 RRF 混合召回，SQL 内进行外部模型调用
- REST 与 MCP 接口供 Agent 直接访问数据库引擎
- 自动 Zone Maps 替代手动索引的查询加速机制
- 复用 MySQL 客户端/驱动，支持 binlog 与半同步复制

## 适用场景

- 同一份业务数据上同时跑事务读写与分析查询
- 给 AI Agent 提供带向量检索和模型调用的数据存储
- 用现有 MySQL 客户端与 JDBC 生态接入新数据库
- 通过 MCP 让 Agent 直接读写业务数据

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: wodenbase is a general-purpose database built in Rust for **HTAP (hybrid
> L21: vector retrieval and external model calls extend these workflows through
> L34: |**Built for AI agents**|Native vectors, RRF hybrid retrieval, SQL model calls, and REST/MCP access connect agents 

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 271 --> 275
    line [272, 274, 274]
```

2026-12-10 272 → 2026-12-13 274（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9cc9f9cccab0` · [字段定义](../../DATASET.md)*
