# cubrid-lab/cubrid-mcp-server

⭐ 36 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cubrid-lab/cubrid-mcp-server) · [官网](https://cubrid-lab.github.io/cubrid-mcp-server/) · 组织维护

**让 LLM 通过 MCP 检查 CUBRID 数据库并执行只读查询的服务器**

面向 CUBRID 数据库的 MCP 服务器：向 MCP 客户端暴露 12 个工具，覆盖表名列表、模式定义、索引、执行计划、行数统计与只读 SQL 执行，另以只读 Resources 暴露模式元数据与主题指南，并提供若干 Prompt 模板。默认启用 SQL 白名单强制只读，写入需显式 opt-in 且仅限单条 DML；要求外部已运行的 CUBRID 10.2–11.4 broker。通过 PyPI（uvx/pipx）或源码运行，附 Claude Desktop、Claude Code、Cursor 配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 MCP 工具：模式检查、执行计划、行数统计与只读 SQL
- 只读 SQL 白名单（SELECT/SHOW/DESC/WITH），多语句与写操作默认拒绝
- opt-in 写模式仅注册单条 DML 的 execute_write，DDL 不支持
- 多连接支持：同一进程服务多个 CUBRID 数据库，独立只读开关

## 适用场景

- 让 Claude Desktop / Cursor 等客户端安全探索 CUBRID 库结构
- 以只读账号让 LLM 回答数据问题并生成 SQL
- 从 MySQL 迁移到 CUBRID 时转换查询语法
- LLM 会话中审计每条执行的语句

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: A Model Context Protocol server for CUBRID, enabling LLMs to safely inspect schemas and execute read-only queries vi
> L26: |`all_table_names`|List every user table in the database|
> L35: |`execute_query`|Run read-only SQL with automatic output truncation|

## 星数曲线

```mermaid
xychart-beta
    title "cubrid-lab/cubrid-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-18", "2026-11-20", "2026-12-08"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-08 34 → 2026-12-08 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fce62c978a43` · [字段定义](../../DATASET.md)*
