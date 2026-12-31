# elitan/kvist

⭐ 265 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/elitan/kvist) · 个人维护

**给每个 AI agent 独立数据库分支的 Postgres 兼容数据库**

用 Rust 从零实现的 Postgres 兼容数据库，通过写时复制让创建分支不复制数据：每个 agent 获得独立连接串与密码的分支，用后可重置或删除，支持 TTL 自动清理、每 git worktree 一分支、pg_dump 导入及 MCP server 供 agent 操作分支。提供 docker 镜像、安装脚本与 cargo 源码安装，含仪表盘与 REST API 的完整服务器。README 自述项目尚处早期，首个版本未发布，自测显示性能低于 PostgreSQL 且不支持多数 Postgres 扩展。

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

- 毫秒级创建分支，1000 分支约 1 MB 额外磁盘（官方测试数据）
- 每分支独立连接串与密码，TTL 自动删除
- 内置 MCP server 供 agent 创建、查询、重置分支
- 内置 vector、pg_trgm、rum 搜索，索引随分支复制

## 适用场景

- 给 coding agent 提供可随意改坏的一次性测试数据库
- CI 与测试运行中每个任务用独立分支跑数据库相关测试
- 自托管场景为预览环境按需创建和销毁数据库分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Give every AI agent its own database.
> L145: `kvistdb mcp` is an MCP server with tools to look at a schema, try out SQL, and create, query, compare, reset and 
> L201: - **You need a proven production database.** Kvist is young. Keep the original of any data you can't lose somewher

## 星数曲线

```mermaid
xychart-beta
    title "elitan/kvist 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 215 --> 269
    line [219, 220, 265, 265]
```

2026-12-26 219 → 2026-12-31 265（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `162101923e03` · [字段定义](../../DATASET.md)*
