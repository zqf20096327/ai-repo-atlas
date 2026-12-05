# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向 Bun/Node 开发者的任务队列：调度、DLQ 与工作流，无需 Redis**

bunqueue 是运行在 Bun 上的任务队列、调度器与工作流引擎，支持三种部署形态：嵌入 Bun 进程（内存或单文件 SQLite）、独立服务器（单二进制/Docker）、以及基于 PostgreSQL 的多 broker 高可用。内置重试、cron、限流、DLQ、SQLite S3 备份、父子流与 BullMQ 兼容 API，提供 Node/Deno/Python/Go/Rust 四种官方 SDK，附带 MCP Server（79 个工具）、终端 TUI 与 Web 监控面板。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种运行形态：Bun 嵌入进程、独立服务器（二进制/Docker）、PostgreSQL 多 broker HA
- 内置 DLQ、cron、限流、公平 FIFO、原子父子流与 SQLite S3 备份
- BullMQ 兼容 API 支持迁移，四语言官方 SDK 共享同一协议
- 内置 MCP Server（79 个主工具）供 AI agent 调用队列操作

## 适用场景

- 在 Bun 或 Node 应用中做后台任务与定时任务调度
- 用 PostgreSQL 多 broker 部署高可用任务队列
- 让 AI agent 通过 MCP 管理与触发队列任务
- 从 BullMQ 迁移到无需 Redis 的队列方案

## 场景标签

 · 领域:开发工具/基础设施

## 证据(README 行号)

> L11:  High-performance job queue, scheduler, and workflow engine. No Redis.
> L134: ### Built-in MCP Server (AI agents)
> L49: Add `dataPath: './jobs.db'` to `Queue` and `Worker` to persist jobs to a single SQLite file across restarts.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f3920fc31361` · [字段定义](../../DATASET.md)*
