# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**Bun 上的任务队列/调度/工作流引擎，内置 MCP 供 AI agent 调用**

运行于 Bun 的作业队列、调度器与工作流引擎，默认使用内存或单文件 SQLite 存储，可通过 Docker、单二进制或 Bun CLI 以独立服务器方式运行，扩展时以 PostgreSQL 17–19 作多 broker 存储。内置重试、优先级、cron、限速、DLQ、SQLite S3 备份与 BullMQ 兼容 API，提供 Node/Deno/Bun/Python/Go/Rust 五种官方 SDK。附带 79 个工具的内置 MCP 服务器供 AI agent 接入，并提供 TUI 监控、doctor 诊断与 web 仪表盘。README 含与 BullMQ 的基准对比数据，也列出了持久磁盘模式下 Redis AOF 吞吐更高的场景。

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

- 三种运行形态：Bun 进程内嵌入、独立服务器、PostgreSQL 多 broker HA
- 提供 Node/Deno/Bun/Cloudflare Workers/Python/Go/Rust 官方 SDK，共享同一协议
- 内置 MCP 服务器（79 个主工具）支持 stdio 与 Streamable HTTP 接入 AI agent
- 工作流引擎支持 saga、分支与 human-in-the-loop

## 适用场景

- 在 Bun 应用中嵌入持久化后台任务队列
- 多语言服务通过独立队列服务器收发作业
- 让 AI agent 通过 MCP 直接管理队列与作业
- 基于 cron 与工作流编排任务流水线

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  High-performance job queue, scheduler, and workflow engine. No Redis.
> L134: ### Built-in MCP Server (AI agents)
> L29: > Only the server and embedded runtime require Bun (`>= 1.4.0`). Producers and workers run from Node.js, Deno, Bun,

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 587 --> 604
    line [588, 591, 592, 593, 594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-06 588 → 2026-12-06 602（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f62464da2162` · [字段定义](../../DATASET.md)*
