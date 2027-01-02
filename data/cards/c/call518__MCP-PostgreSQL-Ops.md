# call518/MCP-PostgreSQL-Ops

⭐ 164 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/call518/MCP-PostgreSQL-Ops) · [官网](https://deepwiki.com/call518/MCP-PostgreSQL-Ops) · 个人维护

**给 AI 助手提供 PostgreSQL 只读运维观测的 MCP 服务器**

一个 MCP 服务器，让 Claude Desktop、OpenWebUI 等 MCP 客户端通过自然语言检查 PostgreSQL 服务器：将提问转换为预定义的只读 SQL（READ ONLY 事务），返回慢查询、锁/死锁、表膨胀、VACUUM/autovacuum、索引、复制、WAL 与容量等诊断证据，并提供基于实测活动的配置建议（get_configuration_advisor）。支持 PostgreSQL 12–18 自动适配版本视图，核心功能无需扩展（pg_stat_statements 可选增强），兼容 RDS/Aurora 与 PgBouncer 等代理。安装途径包括 Claude Desktop 扩展（MCPB）、uvx/pip、源码，以及带演示数据库的 Docker Compose 栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 只读工具，预定义 SQL，禁止任意 SQL 执行
- 自动适配 PostgreSQL 12–18 的版本特定视图
- 配置 advisor 两次读取设置与统计并给出带证据的分级结论
- 支持 stdio 与 Streamable HTTP 传输，可接 Claude Desktop / OpenWebUI / MCPO

## 适用场景

- 用自然语言排查慢查询、阻塞会话与死锁
- 定位需要 VACUUM 的膨胀表并安排维护
- 在 RDS/Aurora 上以最小权限监控账号做日常巡检
- 通过 Docker Compose 栈搭建带演示数据的 MCP 学习环境

## 场景标签

 · 领域:数据库运维/AI 工具集成

## 证据(README 行号)

> L21: MCP-PostgreSQL-Ops lets Claude, OpenWebUI, and other MCP clients inspect a
> L216: PostgreSQL 12–18, queried with read-only SQL. This server supports the `stdio`

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-PostgreSQL-Ops 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2027-01-02"]
    y-axis "stars" 163 --> 166
    line [164, 165, 164, 164]
```

2026-12-04 164 → 2027-01-02 164（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9c73c3e135f7` · [字段定义](../../DATASET.md)*
