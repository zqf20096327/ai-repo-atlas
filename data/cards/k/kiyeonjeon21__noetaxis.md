# kiyeonjeon21/noetaxis

⭐ 27 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kiyeonjeon21/noetaxis) · [官网](https://noetaxis.dev) · 个人维护

**面向 agent 的本地优先数据工作区：理解数据并跨设备续接分析**

Rust 构建的本地优先数据工作区，解决人与 agent 不理解数据结构的问题：通过 schema、query、profile、discover、model 等命令提供数据源发现、只读查询、列画像、关系发现与语义模型，并把学习结果持久化为可人工审批的 Data Context Graph。支持 SQLite、DuckDB、CSV/Parquet/JSON 与 PostgreSQL 源，所有查询强制只读。Phase 4/5 提供持久守护进程 noetaxisd 与 MCP 服务器，agent 可经 MCP 发现数据、执行受策略约束的只读查询、提出需人工批准的语义修正，并支持跨设备会话续接。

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

- MCP 服务器提供 9 个只读发现工具与 execute_query/inspect_artifact 两个查询工具
- 所有源强制只读，语义修正提案需人工批准才写入图谱
- 守护进程跨设备会话续接，重启后未完成查询标记为 interrupted
- 查询策略限制行数、字节、超时与允许的数据源集合

## 适用场景

- 让 Claude Code 等 agent 通过 MCP 安全地探索和查询数据库
- 为团队维护带人工审批流程的数据语义图谱
- 在一台设备上开始数据分析，换设备后续接会话

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: The unsolved problem is that **people and agents don't understand their data**: which tables exist, what each field 
> L78: Phase 5 adds `noetaxis mcp`, a Model Context Protocol server over stdio that an external agent launches as a child 

## 星数曲线

```mermaid
xychart-beta
    title "kiyeonjeon21/noetaxis 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-16 27 → 2026-12-21 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4a9e2b760126` · [字段定义](../../DATASET.md)*
