# egeominotti/bunqueue

⭐ 602 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**给 Bun/Node 开发者的免 Redis 任务队列与调度引擎**

基于 Bun 的任务队列、调度器与工作流引擎，默认以内存或单文件 SQLite 存储，扩容时可切换 PostgreSQL 17–19 多代理部署。提供重试退避、优先级、cron、限流、DLQ、父子任务流、SQLite S3 备份，以及 BullMQ 兼容 API 用于迁移。服务端与嵌入式运行时需 Bun ≥1.4.0；生产者/工作者可从 Node.js、Deno、Python、Go、Rust 等运行时通过官方 SDK 接入。内置 MCP Server（79 个工具）供 AI agent 调用，附 CLI 监控 TUI 与 Web 仪表盘。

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

- 默认 SQLite 存储、免 Redis，可切换 PostgreSQL 多代理高可用
- BullMQ 兼容 API，支持迁移
- 内置 MCP Server，79 个工具供 AI agent 经 stdio/HTTP 调用
- 官方 SDK 覆盖 Node.js/Deno/Bun/Python/Go/Rust

## 适用场景

- 在 Bun 应用中嵌入持久化后台任务队列
- 用 cron 与重试策略调度定时与失败重试作业
- 让 AI agent 通过 MCP 工具直接管理队列与工作流
- 从 BullMQ+Redis 迁移到 SQLite/PostgreSQL 后端

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  High-performance job queue, scheduler, and workflow engine. No Redis.
> L134: ### Built-in MCP Server (AI agents)
> L148: bunx bunqueue-dashboard          # web UI (beta) — live demo: https://egeominotti.github.io/bunqueue-dashboard/

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 11 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-10"]
    y-axis "stars" 590 --> 604
    line [591, 592, 593, 594, 595, 597, 599, 602, 603, 602, 602]
```

2026-11-11 591 → 2026-12-10 602（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1ac774445147` · [字段定义](../../DATASET.md)*
