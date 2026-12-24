# haymon-ai/dbmcp

⭐ 34 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**隐私优先的 SQL 数据库 MCP 服务器，向 AI 客户端脱敏查询结果**

一个 MCP 服务器，位于 SQL 数据库与 AI 客户端之间：默认对查询结果中的邮箱、电话、银行卡号、证件号、API 密钥等 51 种模式数据进行替换脱敏，可用本地模型补充人名/地名识别，并支持按列名设置跟随数据流动的改写规则。支持 MySQL、MariaDB、PostgreSQL、SQLite 四种后端，提供 schema 发现、read/write/explain 工具，默认只读，支持 stdio 与 HTTP 传输、SSH 隧道、多数据源与分层配置。通过安装脚本、npm、Docker、Cargo 分发，提供 Claude Code/Codex 插件。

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

- 默认脱敏 51 种内置数据类型，keyed token 保持等值可聚合/连接
- 列规则跟随数据：别名、视图、CTE、join、union 中均改写
- 默认只读，AST 级 SQL 校验、单语句限制、危险函数拦截
- stdio 与 HTTP 双传输，SSH 隧道与多数据源单进程服务

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端安全查询生产数据库
- GDPR/DLP 场景下防止敏感数据进入 AI 上下文
- 通过 MCP 为助手提供带脱敏的数据库只读访问

## 场景标签

 · 领域:数据库工具/LLM 基础设施

## 证据(README 行号)

> L8: The privacy first MCP server for SQL databases.
> L24: - **MCP tools** — schema discovery (`objects`), data access (`read`, `write`), and `explain`. Read-only mode hides 
> L26: - **Transports** — stdio (for Claude Desktop, Cursor) and HTTP (for remote/multi-client)

## 星数曲线

```mermaid
xychart-beta
    title "haymon-ai/dbmcp 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-25 33 → 2026-12-24 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `231139440524` · [字段定义](../../DATASET.md)*
