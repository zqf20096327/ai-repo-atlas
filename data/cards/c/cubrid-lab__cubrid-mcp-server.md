# cubrid-lab/cubrid-mcp-server

⭐ 36 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cubrid-lab/cubrid-mcp-server) · [官网](https://cubrid-lab.github.io/cubrid-mcp-server/) · 组织维护

**让 LLM 客户端通过 MCP 检查 CUBRID 数据库并执行只读查询**

面向 CUBRID 数据库的 Model Context Protocol 服务器，通过 pycubrid 连接数据库，向 MCP 客户端暴露 11 个只读工具（表清单、schema 元数据、索引、执行计划、行数统计、健康检查等）与 schema 类 MCP Resources，并提供 9 个指导性 Prompt 模板。默认启用 SQL 白名单强制只读，写入需通过环境变量显式开启且仅限单条 DML。支持多连接配置、输出截断、超时与审计日志等可调参数，通过 uvx/pipx 从 PyPI 运行或源码安装，文档给出 Claude Desktop、Claude Code 与 Cursor 的接入配置。要求 Python 3.11+ 和可访问的 CUBRID 10.2–11.4 broker。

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

- 11 个 MCP 工具覆盖 schema 检查、执行计划与只读查询
- 默认 SQL 白名单只读强制，写模式默认关闭且仅限单条 DML
- schema 元数据同时以 MCP Resources 形式暴露
- 支持单进程多连接与按连接独立的只读/审计配置

## 适用场景

- 让 Claude Desktop 或 Cursor 直接查询 CUBRID 数据库的表结构与数据
- 让 AI 客户端以受控只读方式做数据分析
- 从 MySQL 迁移到 CUBRID 时转换 SQL 方言

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: A Model Context Protocol server for CUBRID, enabling LLMs to safely inspect schemas and execute read-only queries vi
> L226: The server is **read-only by default**. A code-level SQL whitelist allows only `SELECT`, `SHOW`, `DESC`, `DESCRIBE

## 星数曲线

```mermaid
xychart-beta
    title "cubrid-lab/cubrid-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-25 36 → 2026-12-24 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2a70bc978188` · [字段定义](../../DATASET.md)*
