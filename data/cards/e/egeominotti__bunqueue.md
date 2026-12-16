# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**给后台任务与 AI/GPU 应用提供的作业队列，默认 SQLite 存储**

MIT 许可的作业队列与工作流引擎，覆盖队列、重试、cron、LLM TPM 限流、SSE 流式转发、标签路由、DLQ、S3 备份与 79 个 MCP 工具。默认使用 SQLite WAL 存储，多 broker 高可用场景切换 PostgreSQL 17-19；服务端与嵌入式运行时要求 Bun ≥1.4.0，生产者/工作进程可从 Node.js、Deno、Cloudflare Workers、Python、Go、Rust 接入，并提供四语言官方 SDK 与 BullMQ 兼容 API 及迁移文档。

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

- 默认 SQLite WAL 存储，多 broker 模式使用 PostgreSQL 17-19 与 SKIP LOCKED/fenced leases/failover
- 加权 TPM 限流与按标签的 GPU/能力路由（H100/A100、区域、热模型 worker）
- SSE 流式转发 LLM token，支持 Last-Event-ID 回放与多 broker 扇出
- 提供 Node/Deno/Bun/Workers、Python、Go、Rust 四套官方 SDK 与 79 个 MCP 工具

## 适用场景

- 为后台任务和定时任务部署持久化队列
- 在一条队列上按 GPU 型号/区域路由 LLM 推理 worker
- 将 worker 产生的 LLM token 流式推送到浏览器或 SDK
- 从 BullMQ 迁移现有队列代码

## 场景标签

 · 领域:基础设施/任务队列

## 证据(README 行号)

> L11:  MIT job queue and workflow engine for background jobs, AI apps, and GPU workers.
> L12:  Queues, retries, cron, LLM TPM rate limits, live SSE streaming, tag routing, workflows, and 79 MCP tools on SQLite
> L30: > Only the server and embedded runtime require Bun (`>= 1.4.0`). Producers and workers run from Node.js, Deno, Bun,

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-16"]
    y-axis "stars" 592 --> 604
    line [593, 594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-17 593 → 2026-12-16 602（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e272c1eeebc4` · [字段定义](../../DATASET.md)*
