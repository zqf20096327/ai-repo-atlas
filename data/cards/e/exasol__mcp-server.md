# exasol/mcp-server

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/exasol/mcp-server) · [官网](https://exasol.github.io/mcp-server/main/index.html) · 组织维护

**让 LLM 通过 MCP 读取 Exasol 数据库元数据与查询数据**

Exasol 官方的 MCP 服务器：向 LLM 提供读取 Exasol 数据库的工具集，包括枚举 schema、表、视图、函数与 UDF 脚本等元数据（带过滤与关键字搜索）、描述对象结构（列/约束/参数）以及执行数据读取 SQL 查询。可本地部署配合 MCP 客户端（如 Claude Desktop），也可作为远程 HTTP 服务器运行，通过环境变量与可选 JSON 文件配置数据库连接，以 Python 包形式分发，要求 Python >= 3.11.5。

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

- 枚举并过滤数据库对象，支持关键字搜索
- 描述表、函数、脚本的结构与参数
- 执行数据读取 SQL 查询
- 支持本地 MCP 与远程 HTTP 两种运行模式

## 适用场景

- 让 Claude Desktop 等 MCP 客户端直接查询 Exasol 数据库
- 通过 LLM 浏览和检索数据库元数据
- 远程部署 MCP 服务器供多客户端接入

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Provides an LLM access to the Exasol database via MCP tools. Includes the
> L117: The MCP server can be deployed either locally, as described above, or as a remote HTTP

## 星数曲线

```mermaid
xychart-beta
    title "exasol/mcp-server 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ee338bc0c504` · [字段定义](../../DATASET.md)*
