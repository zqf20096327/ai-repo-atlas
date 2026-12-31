# designcomputer/mysql_mcp_server

⭐ 1,430 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/designcomputer/mysql_mcp_server) · [官网](https://designcomputer.com) · 个人维护

**让 AI 应用安全访问 MySQL 数据库的 MCP 服务器**

实现 Model Context Protocol 的服务器组件，在 AI 应用（宿主/客户端）与 MySQL 数据库之间提供受控接口。支持 STDIO 与 Streamable HTTP (SSE) 两种传输模式，提供 execute_sql、get_schema_info、get_table_sample 三个工具及 explore_database、analyze_table 两个多步工作流 prompt。通过环境变量配置数据库连接，支持多数据库模式、SSH 隧道、SSL/TLS，并要求创建只读用户以最小权限方式部署。提供托管部署（Fronteir AI 代运行）与 PyPI 本地安装两种方式。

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

- 提供 execute_sql / get_schema_info / get_table_sample 三个 MCP 工具与两个引导式 prompt
- 支持 STDIO 与 SSE/HTTP 两种传输模式
- 标识符白名单校验防 SQL 注入，日志中自动掩码密码与 SSH 私钥
- 多实例场景支持 TOOL_NAME_PREFIX 工具名前缀

## 适用场景

- 在 Claude Desktop / Claude Code 中探索和分析 MySQL 数据库
- 通过 AI 客户端以受控方式执行 SQL 查询并查看表结构
- 远程/自托管部署时通过 SSE 模式提供数据库访问接口

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) implementation that enables secure interaction with MySQL databases. This server comp
> L7: > **Note**: MySQL MCP Server supports both standard input/output (STDIO) and Streamable HTTP (SSE) transport modes. 
> L16: - Execute SQL queries with proper error handling

## 星数曲线

```mermaid
xychart-beta
    title "designcomputer/mysql_mcp_server 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1422 --> 1433
    line [1424, 1423, 1424, 1425, 1427, 1426, 1428, 1429, 1430, 1431, 1432, 1431, 1432, 1431, 1430, 1430]
```

2026-12-02 1,424 → 2026-12-31 1,430（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7dd7d7e3731c` · [字段定义](../../DATASET.md)*
