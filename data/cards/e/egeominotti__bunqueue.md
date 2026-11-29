# egeominotti/bunqueue

⭐ 599 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**为 Bun 生态提供无需 Redis 的任务队列与定时调度**

面向 Bun/Node.js 等运行时的任务队列库与服务，默认使用内存或单文件 SQLite 持久化，扩展时支持 PostgreSQL 16–18 多 broker 模式。提供 DLQ、cron 调度、S3 备份、任务流依赖（FlowProducer）与内置 MCP server（79 个工具，供 AI agent 控制队列）。API 兼容 BullMQ/BullMQ Pro 的 Queue/Worker/QueuePro 等接口。部署方式包括嵌入式库、Docker 服务器（四种 Linux 基础镜像变体）、独立可执行文件与多语言客户端（Node/Deno/Python/PHP/Go/Rust/Elixir）。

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

- 默认无需外部基础设施：内存或单文件 SQLite，PostgreSQL 多 broker 可选
- 内置 MCP server，含 79 个工具供 AI agent 操控队列
- 兼容 BullMQ/BullMQ Pro API（Queue/Worker/FlowProducer/QueuePro 等）
- 提供 DLQ、cron、限流、重试退避、S3 备份等服务端能力

## 适用场景

- 为 AI agent 搭建带调度能力的任务队列
- 不想运维 Redis 的单机或嵌入式部署
- 用 PostgreSQL 多 broker 横向扩展 worker 集群
- 从 BullMQ 迁移既有 Node/Bun 任务队列代码

## 场景标签

 · 领域:开发工具/消息队列基础设施

## 证据(README 行号)

> L11:  High-performance job queue for Bun. Memory or one-file SQLite; PostgreSQL 16–18 multi-broker when you scale.
> L249: - **MCP server included** — 79 primary tools; AI agents get full queue control out of the box
> L245: - **BullMQ and BullMQ Pro-compatible API** — `Queue`, `Worker`,

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 587 --> 600
    line [589, 590, 591, 588, 591, 592, 593, 594, 595, 597, 599, 599]
```

2026-10-27 589 → 2026-11-29 599（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5f87da486af4` · [字段定义](../../DATASET.md)*
