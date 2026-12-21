# call518/MCP-PostgreSQL-Ops

⭐ 164 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/call518/MCP-PostgreSQL-Ops) · [官网](https://deepwiki.com/call518/MCP-PostgreSQL-Ops) · 组织维护

**让 AI 助手通过 MCP 只读巡检 PostgreSQL 的运维工具集**

一个 MCP 服务器，把 30 余个预定义只读 SQL 封装为工具，供 Claude Desktop、OpenWebUI 等 MCP 客户端以自然语言查询 PostgreSQL 的慢查询、锁/死锁、表膨胀、VACUUM/autovacuum、索引、复制、WAL 与容量等信息；自动适配 PG 12–18 的视图差异，核心功能无需扩展，另提供基于两次采样的配置建议器。所有工具在 READ ONLY 事务中执行，无任意 SQL 通道；部署支持 .mcpb 扩展、uvx/pip、源码及 Docker Compose 栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 只读工具覆盖性能、锁、膨胀、VACUUM、索引、复制、WAL、容量
- 自动适配 PostgreSQL 12–18 的版本差异视图与列
- 配置建议器两次采样比对设置与实测活动，逐条给出证据与依据
- 经 PgBouncer、Pgpool-II、ProxySQL 与流备库测试，兼容 RDS/Aurora

## 适用场景

- DBA 用自然语言巡检慢查询、锁等待与表膨胀
- 在 RDS/Aurora 托管库上做只读健康检查
- 接入 OpenWebUI 让团队对话式查询数据库状态

## 场景标签

 · 领域:数据库/运维工具

## 证据(README 行号)

> L23: MCP-PostgreSQL-Ops lets Claude, OpenWebUI, and other MCP clients inspect a
> L28: - **Read-only tools:** no arbitrary SQL execution or data-changing operations.
> L174: - **Operational evidence, not arbitrary SQL:** every tool uses a predefined

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-PostgreSQL-Ops 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-19", "2026-12-21"]
    y-axis "stars" 163 --> 166
    line [164, 165, 164, 164]
```

2026-11-22 164 → 2026-12-21 164（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `67897eefd4c3` · [字段定义](../../DATASET.md)*
