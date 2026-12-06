# call518/MCP-PostgreSQL-Ops

⭐ 165 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/call518/MCP-PostgreSQL-Ops) · [官网](https://deepwiki.com/call518/MCP-PostgreSQL-Ops) · 组织维护

**MCP 服务器：让 AI 客户端以自然语言只读巡检 PostgreSQL**

一个 MCP 服务器，提供 30+ 只读工具，把 AI 客户端（Claude Desktop、OpenWebUI 等）的自然语言问题转换为预定义的只读 SQL，用于检查 PostgreSQL 的慢查询、锁、膨胀、VACUUM/autovacuum、索引、复制、WAL 与容量。支持 PostgreSQL 12–18 并自动适配版本视图差异，核心工具无需扩展。安装方式包括 Claude Desktop 扩展（.mcpb）、uvx、Docker Compose（含 OpenWebUI 与演示库）与源码检出；生产环境建议使用最小权限监控账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 只读工具：无任意 SQL 执行或改数据操作
- 支持 PostgreSQL 12–18，自动检测版本专属视图与列
- 核心监控无需扩展即可工作，pg_stat_statements/pg_stat_monitor 可选增强
- 多种部署：Claude Desktop 扩展 / uvx / Docker Compose / 源码

## 适用场景

- 用自然语言向 AI 客户端查询数据库当前连接与阻塞会话
- 定位消耗执行时间最多的慢查询并获取诊断证据
- 巡检表膨胀、VACUUM 与 autovacuum 状态
- 管理 RDS/Aurora 等托管服务的常规监控

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: MCP-PostgreSQL-Ops lets Claude, OpenWebUI, and other MCP clients inspect a
> L26: - **Read-only tools:** no arbitrary SQL execution or data-changing operations.
> L184: - **Multiple clients:** Claude Desktop, OpenWebUI, any Streamable HTTP MCP

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-PostgreSQL-Ops 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-05", "2026-12-06"]
    y-axis "stars" 162 --> 166
    line [163, 164, 165, 165]
```

2026-11-06 163 → 2026-12-06 165（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `734fa426a953` · [字段定义](../../DATASET.md)*
