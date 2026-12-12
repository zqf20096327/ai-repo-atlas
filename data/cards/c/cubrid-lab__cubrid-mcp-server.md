# cubrid-lab/cubrid-mcp-server

⭐ 36 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/cubrid-lab/cubrid-mcp-server) · [官网](https://cubrid-lab.github.io/cubrid-mcp-server/) · 组织维护

**面向 CUBRID 数据库的 MCP 服务器，让 LLM 检查 schema 并执行只读查询**

基于 Python/pycubrid 与 FastMCP 实现的 Model Context Protocol 服务器，为 CUBRID 数据库提供 11 个只读工具（表名列举、schema 元数据、索引、执行计划、行数统计等）与只读 MCP Resources；默认启用 SQL 白名单强制只读，写操作需通过环境变量显式开启且仅限单条 DML。支持多连接配置、审计日志与输出截断参数，可通过 uvx/pipx 从 PyPI 运行或从源码安装，并提供 Claude Desktop、Claude Code、Cursor 的 MCP 配置示例。要求 Python 3.11+ 与外部运行的 CUBRID 10.2–11.4 broker。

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

- 11 个只读工具 + 只读 MCP Resources（schema/指南）
- 默认只读：SQL 白名单限制 SELECT/SHOW/DESC/WITH
- 可选写模式仅注册单条 INSERT/UPDATE/DELETE 工具
- 支持同一进程配置多个 CUBRID 连接并独立开关只读

## 适用场景

- 让支持 MCP 的客户端检查 CUBRID 数据库 schema 并执行只读查询
- 用执行计划工具分析 SELECT 查询的运行方式
- 为多套 CUBRID 数据库提供统一的 LLM 接入通道

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: A Model Context Protocol server for CUBRID, enabling LLMs to safely inspect schemas and execute read-only queries vi
> L226: The server is **read-only by default**. A code-level SQL whitelist allows only `SELECT`, `SHOW`, `DESC`, `DESCRIBE

## 星数曲线

```mermaid
xychart-beta
    title "cubrid-lab/cubrid-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-20", "2026-12-12"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-13 34 → 2026-12-12 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f6fe6d809aee` · [字段定义](../../DATASET.md)*
