# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向 Bun 的高性能任务队列：SQLite 默认、无 Redis、含 MCP**

为 Bun 与多语言客户端提供的任务队列：默认内存或单文件 SQLite 存储，扩展时切换 PostgreSQL 17–19 多 broker 模式。提供死信队列、cron、重试与退避、S3 备份、TCP 服务器模式，并通过原生 MCP server 暴露 79 个工具供 AI agent 直接控制队列。嵌入式模式仅依赖 Bun ≥1.4，也提供 Docker 镜像、独立可执行文件（SHA256 校验、systemd 安装）与 Node/Deno/Python/Go/Rust 客户端。不支持 MySQL。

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

- 默认零外部基础设施：内存或单文件 SQLite，无需 Redis
- MCP server 内置，79 个工具供 AI agent 控制队列
- BullMQ/BullMQ Pro 兼容 API（Queue/Worker/FlowProducer 等）
- PostgreSQL 17–19 多 broker 部署与 DLQ、cron、S3 备份

## 适用场景

- 在 Bun 应用内嵌任务队列做后台作业与定时任务
- 为 AI agent 提供调度器并通过 MCP 直接管理队列
- 用 Docker/独立二进制部署多 broker 集群而不运维 Redis

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  DLQ, cron, SQLite S3 backups, and native MCP. Built for AI agents and automation. No Redis.
> L262: - **MCP server included**: 79 primary tools (plus 3 optional workflow tools) for direct AI agent queue control
> L258: - **BullMQ and BullMQ Pro-compatible API**: `Queue`, `Worker`,

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 587 --> 604
    line [591, 588, 591, 592, 593, 594, 595, 597, 599, 602, 603, 602]
```

2026-11-02 591 → 2026-12-05 602（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `e7c544e98aeb` · [字段定义](../../DATASET.md)*
