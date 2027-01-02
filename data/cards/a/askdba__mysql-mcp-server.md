# askdba/mysql-mcp-server

⭐ 48 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/askdba/mysql-mcp-server) · 个人维护

**面向 AI 客户端的 MySQL/MariaDB 只读 MCP 服务器**

用 Go 编写的 MCP 服务器，通过 stdio 或 HTTP 向 Claude Desktop、Claude Code、Cursor 等客户端暴露 MySQL/MariaDB 的内省与受控只读查询工具：list_databases、describe_table、run_query（行数上限）、vector_search（MySQL 9.0+）等，阻止所有非 SELECT/SHOW/DESCRIBE/EXPLAIN 语句。支持多 DSN 连接切换、查询超时、审计日志、SSH 堡垒隧道、SSL/TLS、HTTP 模式下的令牌鉴权与速率限制。提供 Homebrew、Docker、二进制与源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全只读：阻止所有非 SELECT/SHOW/DESCRIBE/EXPLAIN 语句
- 多 DSN 支持与 MariaDB 10.x/11.x/12.x 原生兼容
- stdio 与 MCP Streamable HTTP 两种传输，HTTP 模式含 Bearer token 与 TLS 要求
- SSH 堡垒隧道与主机密钥校验

## 适用场景

- 让 Claude 桌面端探索数据库结构并执行受控只读查询
- 开发调试时用自然语言查询生产库结构
- 通过 SSH 堡垒访问不可直连的数据库
- 生成 schema 文档与数据分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: A fast, read-only MySQL Server for the Model Context Protocol (MCP) written in Go.
> L11: This project exposes safe MySQL introspection tools to Claude Desktop via MCP. Claude can explore databases, descri
> L21: - MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "askdba/mysql-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-28 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0df35500b556` · [字段定义](../../DATASET.md)*
