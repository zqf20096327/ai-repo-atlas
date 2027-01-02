# elitan/kvist

⭐ 267 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/elitan/kvist) · 个人维护

**给每个 AI agent 一个独立可丢弃分支的 Postgres 兼容数据库**

用 Rust 从零实现的 Postgres 兼容数据库，核心是写时复制的即时分支：每个 agent 获得独立连接串和密码的分支，任务结束即重置或删除，1000 个分支仅约 1 MB 磁盘。提供 branch create/exec/sync/import 命令、TTL 自动删除、MCP server 让 agent 通过工具操作分支，完整版含 dashboard、REST API 与分支代理。需 Rust 与 C 编译器构建；安装器/Docker/Homebrew 渠道尚未发布；作者声明其非 Postgres，仅内置部分扩展，pgbench 读写性能低于 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 写时复制即时分支：1000 分支 59ms 创建、约 1MB 磁盘、单服务器 68MB 内存
- 每分支独立连接串与密码，分支间不可从 SQL 互访
- kvistdb mcp 提供 MCP server，agent 只读 main、可建删分支
- 内置 vector、pg_trgm、rum 搜索，索引随分支复制

## 适用场景

- 给编码 agent 每个任务一个独立数据库分支跑迁移和测试
- CI 或预览环境中运行临时数据库，用完即弃
- 从 PostgreSQL/Neon 导入 dump 到本地自托管实例
- 通过 git worktree 与分支自动同步 .env 连接串

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Give every AI agent its own database.
> L21: With Kvist, every agent gets its own branch:
> L145: `kvistdb mcp` is an MCP server with tools to look at a schema, try out SQL, and create, query, compare, reset and 

## 星数曲线

```mermaid
xychart-beta
    title "elitan/kvist 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 215 --> 271
    line [219, 220, 265, 267, 267]
```

2026-12-26 219 → 2027-01-02 267（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7ed3c7bd6ee3` · [字段定义](../../DATASET.md)*
