# YawLabs/postgres-mcp

⭐ 15 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YawLabs/postgres-mcp) · [官网](https://yaw.sh/mcp-servers/postgres-mcp/) · 组织维护

**面向 AI agent 的 PostgreSQL MCP 服务器：默认只读查询与诊断**

以 MCP 服务器形式连接 PostgreSQL 与 Claude Code、Cursor 等 MCP 客户端：SQL 默认在 BEGIN READ ONLY 事务中运行，通过 ALLOW_WRITES=1 可选开启写入，推荐以最小权限角色作为安全边界。提供 schema 内省、EXPLAIN（含 ANALYZE）、慢查询/索引/锁/复制诊断、健康快照等工具，扩展 PostgreSQL 17-19 的可观测性视图读取，并带结果字节/行数上限、调用超时与会话状态清理。以单个打包文件分发，零运行时依赖，README 称为从零重写、非已归档参考实现的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读事务执行 SQL，扩展协议限制单语句以阻断堆叠注入
- 内省、EXPLAIN、pg_stat_statements 慢查询、索引/膨胀/锁诊断等工具集
- PostgreSQL 17-19 可观测性视图读取与 pg_health 健康快照
- 单文件打包零运行时依赖，结果截断防止撑爆模型上下文

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 查询和分析 Postgres 数据库
- DBA 用 agent 定位慢查询、无用索引与表膨胀
- 以最小权限角色安全地向 agent 暴露只读数据库访问

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Query a PostgreSQL database from Claude Code, Cursor, and any MCP client.** SQL runs in read-only transactions by
> L39: **Added in 0.12 and still current:** `pg_index_advisor`, opt-in audit logging, an `outputSchema` and `structuredCon
> L12: Built and maintained by Yaw Labs.

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/postgres-mcp 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `71f13186a765` · [字段定义](../../DATASET.md)*
