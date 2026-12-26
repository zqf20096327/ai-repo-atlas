# kiyeonjeon21/noetaxis

⭐ 28 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kiyeonjeon21/noetaxis) · [官网](https://noetaxis.dev) · 个人维护

**面向 agent 与分析者的本地优先数据理解工作区**

Rust 编写的本地优先数据工作区，包含 CLI（55 个子命令）与持久化守护进程 noetaxisd。核心机制：以只读方式连接 SQLite、DuckDB、CSV/Parquet/JSON 与 PostgreSQL，提供列剖析、关系发现、语义模型与术语表等数据智能功能，并把学习结果存入可版本化、需人工审批的 Data Context Graph。通过 MCP server 让外部 agent 发现数据、执行只读查询并提交语义修正建议，支持跨设备会话恢复。当前为 pre-1.0，提供 macOS Apple silicon 与 Linux 构建或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只读查询路由：SQLite/PostgreSQL 原生执行，数据文件走内嵌 DuckDB
- MCP server 提供九个只读发现工具与 execute_query/inspect_artifact
- Data Context Graph 记录推断与人工审批，关系过期时标记 stale
- 守护进程支持断线续接、崩溃后中断查询标记与 TLS 设备注册

## 适用场景

- 让 Claude Code 等 agent 通过 MCP 安全地探索数据库并执行只读查询
- 理解陌生数据集的表结构、字段含义与正确的连接关系
- 在多台设备间延续同一个数据分析会话
- 以审批制维护团队共享的数据语义模型与术语表

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L14: The macOS, iOS and iPadOS clients are planned, and the agent and terminal integration is delivered, with an MCP ser
> L17: Agent and terminal integration (Phase 5) is delivered: `noetaxis mcp` serves an agent read-only discovery tools, a 
> L44: `noetaxis profile`, `discover`, `model`, `resolve`, `metric` and `eval engine` are the data intelligence of Phase 3

## 星数曲线

```mermaid
xychart-beta
    title "kiyeonjeon21/noetaxis 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-16 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `717b918725d0` · [字段定义](../../DATASET.md)*
