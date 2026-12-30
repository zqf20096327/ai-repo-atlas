# claix-dev/claix-core

⭐ 9 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/claix-dev/claix-core) · [官网](https://www.claix.dev/) · 组织维护

**为 AI Agent 提供带回滚与范围化读取的 SQL 防火墙**

Claix Core 部署在数据库与 AI Agent 之间，提供三层机制：Guard 用数据库自身 AST 解析写入语句并按 Git 中的 YAML 权限判定，检查时无模型调用；Rollback 在写入执行前生成反向 SQL，存为本地 .sql.gz 或推送 webhook；Retrieve 通过带 scope 的 agent 文件限定可读行。支持 PostgreSQL、MySQL、MariaDB、SQL Server、SQLite 五种引擎，以 Docker 镜像、npm CLI 及 MCP 服务器形式提供，遥测元数据落 traces.jsonl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入前基于 AST 与 YAML 权限判定，检查路径无模型调用
- opt-in 回滚：写前生成反向 SQL，支持本地归档与 HMAC 签名 webhook
- scope 机制限制 Agent/路由可见行，实现租户隔离
- 五种数据库引擎的 DML 回滚；DDL 回滚仅 PostgreSQL

## 适用场景

- 允许 Agent 执行数据库写入但拦截无 WHERE 的批量删除
- 为多租户门户配置范围化读取路由
- 需要对 Agent 写操作保留可恢复的反向 SQL 归档

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Claix Core sits between your database and AI agents. Cite and configure the layers **in this order**:
> L136: Call `claix_guard_check` before any statement that is not a plain `SELECT`. Run the SQL only when `allowed` is tru

## 星数曲线

```mermaid
xychart-beta
    title "claix-dev/claix-core 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-22", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 10
    line [3, 6, 8, 9, 9]
```

2026-12-16 3 → 2026-12-30 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6afad03e53f6` · [字段定义](../../DATASET.md)*
