# haymon-ai/dbmcp

⭐ 34 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**面向 AI 客户端的隐私优先 SQL 数据库 MCP 服务器**

dbmcp 是一个 MCP 服务器，让 Claude Desktop、Cursor 等 AI 客户端以受控方式访问 MySQL、MariaDB、PostgreSQL 和 SQLite。服务器内部对查询结果做脱敏：默认替换邮箱、电话、银行卡号、身份证号、API key 等 51 种内置模式，可选用本地模型识别姓名/地名，并支持按列名配置规则；同值映射为相同 token 以保留聚合与连接能力。默认只读、拒绝无法证明安全的语句、隐藏含敏感值的数据库错误，支持 stdio 与 HTTP 传输、SSH 隧道和多数据源。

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

- 服务器端脱敏：51 种内置数据类型检测，keyed token 保持同值一致
- 列级规则跟随数据（别名/表达式/视图/CTE/join/unions）
- 默认只读 + AST SQL 校验 + HTTP bearer 认证 + Origin/Host 白名单
- 提供 objects/read/write/explain 四个 MCP 工具，支持 stdio 与 HTTP 传输

## 适用场景

- 让 AI 助手查询业务数据库而不接触敏感字段
- 通过自然语言客户端做只读数据分析与 schema 探索
- 经 SSH 隧道访问内网数据库并保持脱敏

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
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-04 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7050071a71d4` · [字段定义](../../DATASET.md)*
