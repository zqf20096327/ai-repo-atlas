# haymon-ai/dbmcp

⭐ 33 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/haymon-ai/dbmcp) · [官网](https://dbmcp.haymon.ai) · 组织维护

**面向 AI 客户端访问 SQL 数据库的隐私优先 MCP 服务器**

dbmcp 是一个 MCP 服务器，充当 AI 客户端与 MySQL/MariaDB/PostgreSQL/SQLite 数据库之间的中间层：查询结果中的邮箱、电话、银行卡号、身份证号、API key 等敏感值在服务器内被替换为带键的令牌，使相同值保持一致以支持计数、分组和连接；48 种内置数据类型检测，可选本地模型补充人名、地名识别；支持列级规则覆盖别名、视图、CTE、join 等路径；默认只读，HTTP 传输支持 bearer 认证，MySQL/MariaDB/PostgreSQL 可经 SSH 隧道连接。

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

- 默认脱敏：敏感值替换为带键令牌，等值保持相等
- 48 种内置数据类型检测，可选本地模型识别人名/地名/公司名
- 四种 MCP 工具：objects、read、write、explain；默认只读
- stdio 与 HTTP 传输；SSH 隧道、bearer 认证、Origin allowlist

## 适用场景

- 让 Claude Desktop/Cursor 等 AI 客户端安全查询含敏感数据的生产库
- 通过 MCP 向 AI 助手暴露只读 SQL 查询能力
- 本地部署中对查询结果做 DLP 脱敏后再交给模型

## 场景标签

 · 领域:数据库工具/AI 基础设施

## 证据(README 行号)

> L8: The privacy first MCP server for SQL databases.
> L24: - **MCP tools** — schema discovery (`objects`), data access (`read`, `write`), and `explain`. Read-only mode hides 
> L26: - **Transports** — stdio (for Claude Desktop, Cursor) and HTTP (for remote/multi-client)

## 星数曲线

```mermaid
xychart-beta
    title "haymon-ai/dbmcp 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-08 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `92dd716d4e5d` · [字段定义](../../DATASET.md)*
