# haymon-ai/dbmcp

⭐ 34 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**面向 SQL 数据库的隐私优先 MCP 服务器**

一个 MCP 服务器，让 AI 客户端读取 SQL 数据库时在服务器端先行脱敏：默认按 48 种内置模式识别邮箱、电话、卡号、证件号、API key 等并替换为带键标记，同值映射保持计数/分组/连接可用；可加列规则与可选本地模型识别姓名地名。支持 MySQL、MariaDB、PostgreSQL、SQLite，提供 objects/read/write/explain 四个工具，默认只读，支持 stdio 与 HTTP 传输、SSH 隧道、bearer 认证与 Origin/Host 白名单。通过安装脚本、npm 等方式分发。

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

- 默认在服务器端脱敏，AI 客户端不接触敏感值；同值同标记保留聚合与连接能力
- 48 种内置数据类型检测含校验和验证，可选本地模型补充姓名/地名
- 列规则随别名、视图、CTE、join、union 追踪；无法证明安全的语句在执行前拒绝
- 默认只读，含 AST SQL 校验、危险函数阻断、HTTP bearer 认证与 Origin 白名单

## 适用场景

- 让 AI 助手查询业务数据库而不暴露客户敏感字段
- 在 Claude Desktop、Cursor 等客户端中以只读方式做数据分析
- 通过 SSH 隧道从本地 MCP 客户端访问内网数据库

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
    x-axis ["2026-11-13", "2026-12-09", "2026-12-12"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-13 33 → 2026-12-12 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5be17d5df669` · [字段定义](../../DATASET.md)*
