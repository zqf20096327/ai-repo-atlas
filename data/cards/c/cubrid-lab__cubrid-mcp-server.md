# cubrid-lab/cubrid-mcp-server

⭐ 36 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/cubrid-lab/cubrid-mcp-server) · [官网](https://cubrid-lab.github.io/cubrid-mcp-server/) · 组织维护

**让 LLM 通过 MCP 只读检查 CUBRID 数据库的 server**

面向 CUBRID 数据库的 Model Context Protocol server：通过 pycubrid 向 MCP 客户端暴露 12 个工具（列出表名、读取 schema、查看索引与执行计划、执行只读 SQL 等），并将 schema 元数据以只读 MCP Resources 与 Prompt 模板形式发布。默认启用代码级 SQL 白名单强制只读，输出截断、超时与审计日志可经环境变量配置；支持单进程内配置多个 CUBRID 连接。写操作默认关闭，需显式 opt-in 才注册 execute_write 工具。README 给出 uvx/pipx/源码三种运行方式及 Claude Desktop、Claude Code、Cursor 的接入配置。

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

- 12 个 MCP 工具覆盖 schema 检查、执行计划与只读 SQL
- 默认 SQL 白名单只读强制，含 SELECT 内副语句（INCR/DECR 等）的专项拦截
- schema 元数据同时以 MCP Resources 与 Prompt 模板暴露
- 支持多连接配置与按连接独立的只读/写入开关

## 适用场景

- 让 Claude Desktop / Cursor 等客户端查询 CUBRID 表结构与数据
- 为接入 LLM 的 CUBRID 数据库配置只读安全通道
- 用自然语言生成并校验 CUBRID 方言 SQL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: A Model Context Protocol server for CUBRID, enabling LLMs to safely inspect schemas and execute read-only queries vi
> L45: Schema metadata is also exposed as read-only MCP Resources, so clients can discover and read schema context without
> L258: The server is **read-only by default**. A code-level SQL whitelist allows only `SELECT`, `SHOW`, `DESC`, `DESCRIBE

## 星数曲线

```mermaid
xychart-beta
    title "cubrid-lab/cubrid-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c7b7b508b859` · [字段定义](../../DATASET.md)*
