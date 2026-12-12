# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向 AI agent/LLM/GPU 负载的 Bun 任务队列与工作流基础设施**

以 Bun 为运行时的任务队列与工作流组件，默认用单文件 SQLite（WAL）持久化，多 broker 高可用场景切换 PostgreSQL 17–19。功能覆盖重试退避、优先级、cron、父子任务流、DLQ、durable saga、S3 备份、SSE token 流式转发，以及内置 79 工具的 MCP server 供 AI agent 调用。针对 LLM 场景提供加权 TPM 限流与 GPU 能力标签路由；提供 Node/Deno/Python/Go/Rust 多语言 SDK，API 与 BullMQ 兼容。服务器与嵌入式运行需 Bun ≥1.4.0，生产者/worker 可用其他运行时。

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

- 内置 79 工具的 MCP server，经 stdio 或 Streamable HTTP 供 AI agent 调用
- 加权 TPM 限流与 GPU 能力标签路由（H100/A100/区域/热模型 worker 同队列）
- SQLite 单文件默认存储，PostgreSQL 多 broker 水平扩展，SQLite S3 备份
- 四种官方 SDK 共享同一 MessagePack TCP v3 协议与 23 项一致性测试套件

## 适用场景

- 为 AI agent 应用做后台任务排队与工作流编排
- 按 TPM 预算对多租户 LLM 调用做限流与 GPU 路由
- 从 BullMQ/Redis 栈迁移到 SQLite/PostgreSQL 队列方案
- 把队列操作以 MCP 工具形式接入 Claude 等 agent 客户端

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  The MIT job queue and workflow backbone for AI agents, LLM APIs &amp; GPU fleets.
> L121: - **Full Queue & Orchestration Core**: retries with jittered backoff, priorities, cron, fair FIFO groups & native 
> L141: ### Built-in MCP Server (AI agents)

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-12"]
    y-axis "stars" 591 --> 604
    line [592, 593, 594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-13 592 → 2026-12-12 602（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a9e75ed58218` · [字段定义](../../DATASET.md)*
