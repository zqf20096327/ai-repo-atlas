# egeominotti/bunqueue

⭐ 604 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向后台任务与 AI 应用的任务队列和工作流引擎**

MIT 许可的作业队列与工作流引擎，用于后台任务、AI 应用与 GPU worker。默认存储为 SQLite WAL，扩展时可切换 PostgreSQL 17-19 多代理（SKIP LOCKED 认领、围栏租约、自动故障转移）。提供重试、cron、DLQ、S3 备份、Saga 工作流、LLM TPM 速率限制、SSE 流式传输、标签路由与 79 个 MCP 工具，并提供 BullMQ 兼容 API。通过 Bun 内嵌、Docker、单二进制或 bunx 运行，官方 SDK 覆盖 Node/Deno/Bun/Cloudflare Workers/Python/Go/Rust。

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

- SQLite WAL 默认存储，PostgreSQL 17-19 多代理高可用
- 加权 TPM 速率限制与按 H100/A100、区域、热模型标签路由 GPU worker
- job.stream() 将 LLM token 流式推送至 SDK 或浏览器，含 Last-Event-ID 回放
- 79 个 MCP 工具与 BullMQ 兼容 API

## 适用场景

- 为 AI 应用调度 LLM 调用并按 TPM 预算限流
- 在共享队列上路由 GPU worker 处理推理任务
- 替代 Redis 依赖，用 SQLite 持久化后台作业
- 通过 cron 与重试策略运行定时与易错任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  MIT job queue and workflow engine for background jobs, AI apps, and GPU workers.
> L12:  Queues, retries, cron, LLM TPM rate limits, live SSE streaming, tag routing, workflows, and 79 MCP tools on SQLite
> L116: - **Complete Queue & Saga Stack:** retries with jittered backoff, priorities, cron, FIFO groups & batches (`QueueP

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-18", "2026-12-19"]
    y-axis "stars" 593 --> 604
    line [594, 595, 597, 599, 602, 603, 602, 603, 603]
```

2026-11-20 594 → 2026-12-19 603（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c2ac3827c5c5` · [字段定义](../../DATASET.md)*
