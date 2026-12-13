# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向开发者与 AI 应用的任务队列与工作流引擎**

MIT 许可的任务队列与工作流引擎，默认以 SQLite WAL 存储，可扩展至 PostgreSQL 多代理高可用部署。提供队列、重试、定时任务、DLQ、S3 备份、Saga 式持久化工作流、SSE 流式转发、TPM 权重限流、按能力标签路由 worker 等机制，并内置 79 个 MCP 工具与 BullMQ 兼容 API。以 npm 包、Docker 镜像、单二进制或 Bun 嵌入模式分发；服务端需 Bun >= 1.4.0，生产者与 worker 支持 Node/Deno/Python/Go/Rust 等运行时。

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

- 默认 SQLite WAL 存储，PostgreSQL 17-19 多代理 HA 与自动故障转移
- BullMQ 兼容 API 并提供迁移指南
- 79 个 MCP 工具（stdio 或 Streamable HTTP），含 claude mcp 接入命令
- 四语言官方 SDK（Node/Deno/Bun/CF Workers、Python、Go、Rust），二进制 MessagePack TCP v3 协议

## 适用场景

- 为 LLM 应用做后台任务编排与 token 预算限流
- 按 GPU 型号/区域标签路由 AI 推理 worker，积压时唤起 spot 溢出池
- 以 SSE 将 worker 产生的 LLM token 流式转发给浏览器或 SDK
- 需要持久化工作流、人工审批节点与 DLQ 的任务系统

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  MIT job queue and workflow engine for background jobs, AI apps, and GPU workers.
> L113: - **Weighted TPM Rate Limiting (`weight`):** enforce 64-bit token budgets per queue, tenant group, and worker with
> L116: - **Complete Queue & Saga Stack:** retries with jittered backoff, priorities, cron, FIFO groups & batches (`QueueP

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-13"]
    y-axis "stars" 591 --> 604
    line [592, 593, 594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-14 592 → 2026-12-13 602（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `34398bf6fa8a` · [字段定义](../../DATASET.md)*
