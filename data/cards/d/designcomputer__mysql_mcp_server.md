# designcomputer/mysql_mcp_server

⭐ 1,431 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/designcomputer/mysql_mcp_server) · [官网](https://designcomputer.com) · 个人维护

**供 AI 客户端安全访问 MySQL 数据库的 MCP 服务器**

实现 Model Context Protocol 的 MySQL 服务器组件，在 AI 应用（如 Claude Desktop、VS Code）与 MySQL 数据库之间提供受控接口：列出表资源、读取表内容、执行 SQL（SELECT/SHOW/DESCRIBE 及 DML，仅支持单条语句）、提供 schema 元数据与最多 20 行的数据采样。支持 STDIO 与 SSE/HTTP 两种传输模式、SSH 隧道、SSL/TLS、多数据库模式、多实例工具名前缀，并通过 .env 或环境变量配置。标识符经白名单校验以防 SQL 注入，日志自动遮蔽密码与 SSH 密钥。需配合 MCP 客户端使用，不作为独立 Python 程序运行。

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

- 提供 execute_sql、get_schema_info、get_table_sample 三个工具及两个多步骤工作流 prompt
- 支持 STDIO 与 SSE/HTTP 传输、SSH 隧道与 SSL/TLS 加密连接
- 多数据库模式与跨库 database.table 查询
- 标识符白名单校验、日志遮蔽凭据等安全机制

## 适用场景

- 让 Claude Desktop / Claude Code 查询和分析 MySQL 数据库
- 通过 AI 客户端探索数据库结构与采样数据
- 以受控接口安全地对数据库执行 SQL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) implementation that enables secure interaction with MySQL databases. This server comp
> L149: The MySQL MCP Server is designed to be integrated with AI applications like Claude Desktop and should not be run d
> L7: > **Note**: MySQL MCP Server supports both standard input/output (STDIO) and Streamable HTTP (SSE) transport modes. 

## 星数曲线

```mermaid
xychart-beta
    title "designcomputer/mysql_mcp_server 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1421 --> 1433
    line [1422, 1423, 1424, 1423, 1424, 1425, 1427, 1426, 1428, 1429, 1430, 1431, 1432, 1431, 1431]
```

2026-11-25 1,422 → 2026-12-24 1,431（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9eb084eb2162` · [字段定义](../../DATASET.md)*
