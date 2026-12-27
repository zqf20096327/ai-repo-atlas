# haymon-ai/dbmcp

⭐ 34 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**面向 SQL 数据库的隐私优先 MCP 服务器：让 AI 客户端安全查询数据**

一个 MCP 服务器，将 MySQL、MariaDB、PostgreSQL、SQLite 数据库接入 Claude Desktop、Cursor 等 AI 客户端。核心机制是在服务器内部对查询结果做脱敏：51 种内置数据类型检测（邮箱、电话、卡号、API key 等）配合校验和验证，可加本地模型识别姓名地名，列规则追踪别名/视图/CTE/联结等路径；默认只读，AST 级 SQL 校验，HTTP 传输支持 bearer 认证与 Origin 允许列表，内置 SSH 隧道，多数据源单进程服务。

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

- 默认开启脱敏：keyed token 保持同值一致性，AI 客户端仍可计数/分组/联结
- 51 种内置敏感数据类型检测，检测在服务器内部运行、无外部服务
- 默认只读 + AST SQL 校验 + 危险函数阻断 + 错误信息拦截
- stdio 与 HTTP 两种传输，支持 SSH 隧道与多数据源

## 适用场景

- 让 Claude Desktop/Cursor 查询公司数据库而不暴露敏感字段
- 通过 MCP 对数据库做 schema 探索与只读分析
- 经 SSH 堡垒机安全连接内网数据库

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
    x-axis ["2026-11-28", "2026-12-09", "2026-12-27"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-28 33 → 2026-12-27 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a2921ba5913d` · [字段定义](../../DATASET.md)*
