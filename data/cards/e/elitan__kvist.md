# elitan/kvist

⭐ 220 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/elitan/kvist) · 个人维护

**给每个 AI agent 一个独立可分支的 Postgres 兼容数据库**

用 Rust 从零实现的 Postgres 协议兼容数据库，核心机制是写时复制的即时分支：为每个 agent 创建独立分支（独立连接串与密码），分支只存储变更数据，可重置、删除或设 TTL 自动销毁。支持从 PostgreSQL/Neon 导入 pg_dump、内置向量与全文检索、MCP 服务器、REST API 与 Web 仪表盘。限制：不支持扩展、触发器、函数与 PL/pgSQL；作者声明产品尚年轻，首个正式版未发布，当前需用 Rust 和 C 编译器自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 即时分支：100,000 行数据库创建 1,000 分支耗时 59ms，仅约 1MB 磁盘
- 每分支独立连接串与密码，agent 无法从 SQL 切换分支
- kvistdb mcp 提供 MCP 服务器，agent 可创建/查询/重置分支但不可改 main
- 兼容 psql/Prisma/Drizzle/sqlx 等 Postgres 生态工具，内置向量与全文检索

## 适用场景

- 给编码 agent 提供可随意破坏和丢弃的独立测试数据库
- CI 中为每次测试运行创建临时数据库分支
- 每个 git worktree 自动绑定一个数据库分支
- 通过 REST API 为平台上的每个用户/任务生成一次性数据库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Give every AI agent its own database.
> L5:  Kvist is a Postgres-compatible database that branches instantly.
> L21: With Kvist, every agent gets its own branch:

## 星数曲线

```mermaid
xychart-beta
    title "elitan/kvist 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 218 --> 220
    line [219, 219]
```

2026-12-26 219 → 2026-12-27 219（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `59030f91d0d8` · [字段定义](../../DATASET.md)*
