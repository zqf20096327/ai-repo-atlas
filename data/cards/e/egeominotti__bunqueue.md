# egeominotti/bunqueue

⭐ 604 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向后台任务与 AI/GPU 工作负载的任务队列与工作流引擎**

基于 Bun 的 MIT 许可任务队列与工作流引擎，默认使用 SQLite WAL 存储，可切换 PostgreSQL 17-19 实现多 broker 高可用（SKIP LOCKED 认领、fenced lease、自动故障转移）。提供重试、优先级、cron、FIFO 分组、DLQ、S3 备份、持久化 saga 工作流、BullMQ 兼容 API，以及 LLM TPM 加权限流、GPU 能力标签路由和 SSE 流式输出。内嵌 79 个 MCP 工具，可注册到 Claude 等 MCP 客户端。提供 Docker、单二进制与 Bun 运行方式。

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

- SQLite WAL 默认存储，PostgreSQL 17-19 多 broker 高可用
- LLM TPM 加权限流与 H100/A100 等能力标签路由
- 79 个 MCP 工具，支持 stdio 与 Streamable HTTP
- BullMQ 兼容 API 与迁移指南，官方 Node/Deno/Python/Go/Rust SDK

## 适用场景

- 为 AI 应用排队 LLM 调用并按租户执行 TPM 限流
- 将 GPU 推理 worker 按机型/区域/热模型路由到同一队列
- 跑定时任务、重试后台作业并将失败作业归入 DLQ
- 用 LLM agent 通过 MCP 工具查询和操作队列

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  MIT job queue and workflow engine for background jobs, AI apps, and GPU workers.
> L114: - **Stateless GPU & Capability Routing (`tags`, `minWaitMs`, `minWaiting`):** route H100/A100, region, or warm-mod

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 594 --> 605
    line [595, 597, 599, 602, 603, 602, 603, 604, 604]
```

2026-11-25 595 → 2026-12-24 604（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `15bec3f787af` · [字段定义](../../DATASET.md)*
