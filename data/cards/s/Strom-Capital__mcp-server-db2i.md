# Strom-Capital/mcp-server-db2i

⭐ 32 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Strom-Capital/mcp-server-db2i) · [官网](https://db2i-mcp.com/) · 组织维护

**让 Claude、Cursor 等 AI 助手安全查询 IBM Db2 for i 的只读 MCP 服务器**

面向 IBM i（AS/400）Db2 数据库的 Model Context Protocol 服务器，通过 IBM i Access ODBC 驱动（默认，无需 Java）、可选 JT400 JDBC 或经 SSH 的 Mapepire 执行只读 SELECT 查询。提供模式/表/视图检查、DDL 生成、目录搜索、表 profiling、YAML 定义的 ERP 业务 SQL 工具、列脱敏、库白名单、JSON 行审计日志、OAuth 2.1 远程登录、CSV/Excel 导出与结果图表视图。支持 stdio 与 Streamable HTTP 双传输，可用连接配置文件访问多套 IBM i 系统。以 npm 包分发，支持 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 SELECT 执行，带结果行数限制、查询超时与库白名单
- 列脱敏与 JSON 行审计日志（SQL 默认哈希存储）
- OAuth 2.1 登录：用户用自身 IBM i 账号通过 claude.ai 自定义连接器接入
- 三种驱动：ODBC（默认）、JT400 JDBC、经 SSH 的 Mapepire

## 适用场景

- 让 Claude/Cursor 直接查询 IBM i ERP 数据做自然语言业务分析
- 为 BI 仓库 profiling 源表、生成 staging DDL 并起草增量抽取
- 开发 REST API 时让 agent 探索 ERP 表结构并校验 SQL
- 在仅开放 SSH 的 IBM i 系统上通过 Mapepire 驱动接入

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: `mcp-server-db2i` is a Model Context Protocol (MCP) server for IBM Db2 for i (Db2i) on IBM i (AS/400). It enables A
> L24: AI clients connect to the MCP Server in one of two ways. Local clients such as Claude Desktop, Claude Code and Curs

## 星数曲线

```mermaid
xychart-beta
    title "Strom-Capital/mcp-server-db2i 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `61612e68a11d` · [字段定义](../../DATASET.md)*
