# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向后台任务与 AI 应用的任务队列，内置 MCP 工具**

MIT 许可的任务队列与工作流引擎，用于后台作业、AI 应用与 GPU worker。提供队列、重试、cron、LLM TPM 速率限制、SSE 流式转发、标签路由、持久化工作流、DLQ、S3 备份与 79 个 MCP 工具；默认存储为 SQLite WAL，多 broker 高可用场景切换 PostgreSQL 17-19。服务端与嵌入式运行时要求 Bun >= 1.4.0；生产者与 worker 支持 Node.js、Deno、Bun、Cloudflare Workers、Python、Go、Rust，提供四种官方 SDK。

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

- SQLite WAL 默认存储，PostgreSQL 多 broker 高可用（SKIP LOCKED/fenced lease/自动故障转移）
- 按 weight 的 TPM 速率限制与基于 tags 的 GPU/区域路由
- job.stream() 将 LLM token 经 SSE 流式转发到 SDK 或浏览器
- 79 个 MCP 工具与 BullMQ 兼容 API 及迁移指南

## 适用场景

- 为 LLM 应用排队与限流后台推理任务
- 用 tags 将任务路由到指定 GPU 型号或区域的 worker
- 把现有 BullMQ 任务队列迁移到本产品
- 通过 MCP 让 agent 查询与操作队列

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  MIT job queue and workflow engine for background jobs, AI apps, and GPU workers.
> L12:  Queues, retries, cron, LLM TPM rate limits, live SSE streaming, tag routing, workflows, and 79 MCP tools on SQLite

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 10 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-14"]
    y-axis "stars" 591 --> 604
    line [592, 593, 594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-15 592 → 2026-12-14 602（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `40a210eb72d3` · [字段定义](../../DATASET.md)*
