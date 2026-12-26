# elitan/kvist

⭐ 219 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/elitan/kvist) · 个人维护

**为每个 AI agent 提供独立可弃分支的 Postgres 兼容数据库**

用 Rust 从零实现的 Postgres 兼容数据库，核心机制是写时复制分支：每个 agent 获得独立分支与独立连接串，分支仅存储改动内容（10 万行数据库建 1000 个分支约 59ms、约 1MB），任务结束即可重置或删除。提供 CLI（branch create/reset/delete）、完整版 REST API 与 Web 仪表盘（支持分支 TTL 自毁），内置向量与全文搜索。限制：不支持 Postgres 扩展、触发器与 PL/pgSQL，pgbench 读写性能低于 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 写时复制即时分支：1000 分支 59ms、约 1MB 磁盘
- 每分支独立连接串与密码，SQL 内无法切换分支
- 内置向量搜索与全文搜索，索引随分支复制
- REST API 支持分支 TTL 到期自删

## 适用场景

- 给编码 agent 各自的数据库分支跑迁移和改数据，出错即弃
- 通过 AGENTS.md 约定让 agent 自动创建自己的分支
- 在自建平台上用 REST API 批量发放带 TTL 的临时数据库

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Kvist is a Postgres-compatible database that branches instantly.
> L21: With Kvist, every agent gets its own branch:
> L63: This prints a normal Postgres connection string. Give it to the agent as `DATABASE_URL`, and it can run migrations,


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c61356cbe158` · [字段定义](../../DATASET.md)*
