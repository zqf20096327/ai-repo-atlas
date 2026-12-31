# call518/MCP-PostgreSQL-Ops

⭐ 164 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/call518/MCP-PostgreSQL-Ops) · [官网](https://deepwiki.com/call518/MCP-PostgreSQL-Ops) · 个人维护

**给 AI 助手提供 PostgreSQL 只读运维观测的 MCP 服务器**

面向 MCP 客户端（Claude Desktop、OpenWebUI 等）的 PostgreSQL 运维服务器，把自然语言请求转换为预定义只读 SQL，返回性能分析、膨胀检测、锁/死锁监控、autovacuum、索引、复制、WAL 与容量等诊断证据。支持 PostgreSQL 12–18 并自动适配版本视图；核心工具无需扩展，pg_stat_statements/pg_stat_monitor 可选；附带配置顾问，按两次采样的活动数据输出分级建议。部署方式包括 Claude Desktop 扩展、uvx/pip 或 Docker Compose 栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 只读工具，全部在 READ ONLY 事务中执行预定义 SQL
- 自动适配 PostgreSQL 12–18 的版本特定视图与列
- 配置顾问：间隔采样设置与活动，输出 CRITICAL/WARNING 等分级结论
- 兼容 RDS/Aurora 及 PgBouncer、Pgpool-II、ProxySQL 场景

## 适用场景

- 通过 Claude Desktop 用自然语言排查慢查询与阻塞会话
- 定期检查哪些表需要 VACUUM 及膨胀情况
- 对数据库配置做基于实测活动的调优建议
- 在只读最小权限账号下做生产库健康巡检

## 场景标签

 · 领域:数据库运维/AI 基础设施

## 证据(README 行号)

> L5: > Give Claude and other AI assistants read-only PostgreSQL observability for
> L21: MCP-PostgreSQL-Ops lets Claude, OpenWebUI, and other MCP clients inspect a
> L188: PostgreSQL 12–18, queried with read-only SQL. This server supports the `stdio`

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-PostgreSQL-Ops 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-19", "2026-12-31"]
    y-axis "stars" 163 --> 166
    line [164, 165, 164, 164]
```

2026-12-02 164 → 2026-12-31 164（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d35124eb80b6` · [字段定义](../../DATASET.md)*
