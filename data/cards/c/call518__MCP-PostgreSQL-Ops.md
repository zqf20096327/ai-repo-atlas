# call518/MCP-PostgreSQL-Ops

⭐ 165 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/call518/MCP-PostgreSQL-Ops) · [官网](https://deepwiki.com/call518/MCP-PostgreSQL-Ops) · 个人维护

**让 AI 助手以只读 MCP 工具检查 PostgreSQL 运维状态的 30+ 工具服务器**

实现 PostgreSQL DBA 观察能力的 MCP 服务器：提供 30+ 只读工具，覆盖慢查询、锁与死锁、bloat、VACUUM/autovacuum、索引使用、复制、WAL 与容量统计，把自然语言请求映射为预定义只读 SQL 并返回证据。自动检测 PostgreSQL 12–18 的版本差异视图与列，核心工具无需扩展即可用。支持 Claude Desktop 扩展（mcpb）、uvx 本地运行、Docker Compose 搭配 OpenWebUI 的 HTTP 部署，以及通过可选 MCPO 代理暴露 OpenAPI 接口。生产环境建议使用最小权限监控账号。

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

- 30+ 只读工具覆盖锁、bloat、VACUUM、索引、复制、WAL 与容量
- 自动适配 PostgreSQL 12–18 的版本差异视图与列
- 三种部署：Claude Desktop 扩展、uvx、Docker Compose + OpenWebUI
- 可选 MCPO 代理将工具暴露为 OpenAPI/Swagger 服务

## 适用场景

- 通过对话排查慢查询与阻塞会话
- 检查需要 VACUUM 的表与 bloat 状况
- 监控复制与 WAL 状态做容量评估
- 在 RDS/Aurora 托管库上做只读运维观测

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: MCP-PostgreSQL-Ops lets Claude, OpenWebUI, and other MCP clients inspect a
> L192: OpenWebUI 0.13 ─ Streamable HTTP ──────┼─> MCP-PostgreSQL-Ops
> L207: |`uvx --python 3.12 mcp-postgresql-ops`|Explicit local configuration|`uv`|

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-PostgreSQL-Ops 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-05", "2026-12-18"]
    y-axis "stars" 163 --> 166
    line [164, 165, 165]
```

2026-11-19 164 → 2026-12-18 165（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a59cc6e9b8f8` · [字段定义](../../DATASET.md)*
