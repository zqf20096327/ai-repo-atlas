# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**给 AI 应用与 GPU worker 提供的后台任务队列与工作流引擎**

MIT 许可的任务队列与工作流引擎，默认使用 SQLite WAL 存储，可扩展至 PostgreSQL 多 broker 主主部署。功能覆盖重试、cron、DLQ、加权 TPM 速率限制、SSE 实时流式输出、标签路由、持久化工作流、S3 备份，并提供 79 个 MCP 工具与 BullMQ 兼容 API。服务端需 Bun >= 1.4.0；客户端 SDK 支持 Node.js、Deno、Python、Go、Rust，可通过 npm、pip、docker 或安装脚本部署。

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

- SQLite 默认存储，PostgreSQL 17-19 多 broker HA 部署
- 79 个 MCP 工具，支持 stdio 与 Streamable HTTP 接入
- 加权 TPM 速率限制与 H100/A100 等标签路由
- BullMQ 兼容 API 及迁移指南

## 适用场景

- 为 LLM 应用调度后台任务并按 token 预算限流
- 将 GPU worker 按型号/区域路由到同一队列
- 把 BullMQ 项目迁移到 SQLite/PostgreSQL 存储
- 通过 MCP 让 AI agent 管理队列任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  MIT job queue and workflow engine for background jobs, AI apps, and GPU workers.
> L12:  Queues, retries, cron, LLM TPM rate limits, live SSE streaming, tag routing, workflows, and 79 MCP tools on SQLite
> L114: - **Stateless GPU & Capability Routing (`tags`, `minWaitMs`, `minWaiting`):** route H100/A100, region, or warm-mod

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-17"]
    y-axis "stars" 593 --> 604
    line [594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-18 594 → 2026-12-17 602（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `87d2f7ad93ff` · [字段定义](../../DATASET.md)*
