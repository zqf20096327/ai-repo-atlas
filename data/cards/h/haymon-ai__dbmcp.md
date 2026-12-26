# haymon-ai/dbmcp

⭐ 34 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**面向 SQL 数据库的隐私优先 MCP 服务器，向 AI 客户端脱敏查询结果**

dbmcp 是一个 MCP 服务器，连接 MySQL、MariaDB、PostgreSQL 和 SQLite，为 AI 客户端提供 schema 发现（objects）、查询（read/write）和执行计划（explain）四类工具。查询结果中的邮箱、电话、卡号、证件号、API key 等 51 种内置类型在服务器内部先被替换为带键 token，保持相同值可分组连接；可按列名配置规则、可选接本地模型识别人名地名。默认只读，无法证明安全的语句在执行前拒绝，并提供 SSH 隧道、HTTP bearer 认证、多数据源等配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 种内置敏感数据类型的模式检测与校验，结果在服务器内脱敏后才交给 AI 客户端
- 带键 token 保持相同值相等，使 AI 仍可计数、分组与连接
- 列级规则覆盖别名、表达式、视图、CTE、join、union 等查询路径
- 默认只读、AST 级 SQL 校验、危险函数阻断与 SSH 隧道

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端安全查询含敏感数据的生产库
- 向 AI 助手开放数据库分析同时防止个人数据外泄
- 通过 SSH 隧道从本地连接内网数据库并做多数据源管理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: The privacy first MCP server for SQL databases.
> L24: - **MCP tools** — schema discovery (`objects`), data access (`read`, `write`), and `explain`. Read-only mode hides 
> L26: - **Transports** — stdio (for Claude Desktop, Cursor) and HTTP (for remote/multi-client)

## 星数曲线

```mermaid
xychart-beta
    title "haymon-ai/dbmcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-27 33 → 2026-12-26 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1bf75953c1fe` · [字段定义](../../DATASET.md)*
