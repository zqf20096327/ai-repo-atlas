# haymon-ai/dbmcp

⭐ 34 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**给 AI 客户端提供脱敏 SQL 数据库访问的 MCP 服务器**

面向 SQL 数据库的 MCP 服务器：在服务器内部对查询结果中的邮箱、电话、银行卡号、身份证号、API key 等敏感值做脱敏替换，AI 客户端只见占位 token，且相同值映射到相同 token 以保留计数、分组与 join 能力。内置 51 种数据类型检测（含校验位验证），支持列级规则跟随别名/视图/CTE/join 等路径，默认只读，结果标记为不可信数据以降低提示注入风险。支持 MySQL、MariaDB、PostgreSQL、SQLite 与 stdio/HTTP 两种传输，面向需让 AI 助手查询数据库的开发者与企业。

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

- 默认在服务器端脱敏敏感值，键控 token 保持等值等价
- 51 种内置数据类型检测，可选本地模型补充人名/地名
- 默认只读模式，AST 级 SQL 校验、多语句与危险函数拦截
- 支持 SSH 隧道、多数据源单进程服务与分层配置

## 适用场景

- 让 Claude/Cursor 等 AI 客户端安全查询生产数据库
- 需要满足 GDPR/DLP 要求的数据脱敏访问
- 通过 SSH 堡垒机远程连接数据库供 AI 分析

## 场景标签

`数据分析` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L8: The privacy first MCP server for SQL databases.
> L24: - **MCP tools** — schema discovery (`objects`), data access (`read`, `write`), and `explain`. Read-only mode hides 
> L26: - **Transports** — stdio (for Claude Desktop, Cursor) and HTTP (for remote/multi-client)

## 星数曲线

```mermaid
xychart-beta
    title "haymon-ai/dbmcp 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-19"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-20 33 → 2026-12-19 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c4918659583f` · [字段定义](../../DATASET.md)*
