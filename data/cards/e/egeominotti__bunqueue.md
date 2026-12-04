# egeominotti/bunqueue

⭐ 603 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/egeominotti/bunqueue) · [官网](https://bunqueue.dev) · 个人维护

**面向 Bun 开发者的任务队列库：内置 SQLite、MCP 与 DLQ，无需 Redis**

bunqueue 是运行在 Bun 上的任务队列，提供嵌入式模式（队列运行在应用进程内，内存或单文件 SQLite 持久化）与独立 TCP 服务器模式（支持 PostgreSQL 16–18 多 broker 扩展）。功能覆盖重试退避、优先级、cron 调度、死信队列、速率限制、FlowProducer 任务依赖。内置 MCP server（79 个主工具）供 AI agent 直接控制队列，客户端 API 兼容 BullMQ/BullMQ Pro。提供 Docker 镜像、独立可执行文件及多语言客户端。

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

- 嵌入式模式默认内存/SQLite，无需 Redis 等外部基础设施
- 内置 MCP server（79 个主工具）供 AI agent 控制队列
- BullMQ/BullMQ Pro 兼容 API（Queue/Worker/FlowProducer/QueuePro）
- PostgreSQL 16–18 多 broker 模式与 DLQ、cron、S3 备份

## 适用场景

- 为 Bun/Node.js 应用添加后台任务与定时调度
- 让 AI agent 通过 MCP 直接管理任务队列
- 不想运维 Redis 的团队部署任务队列
- 通过 PostgreSQL 多 broker 实现多 worker 扩展

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  High-performance job queue for Bun. Memory or one-file SQLite; PostgreSQL 16–18 multi-broker when you scale.
> L249: - **MCP server included**: 79 primary tools (plus 3 optional workflow tools) for direct AI agent queue control

## 星数曲线

```mermaid
xychart-beta
    title "egeominotti/bunqueue 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04"]
    y-axis "stars" 587 --> 604
    line [590, 591, 588, 591, 592, 593, 594, 595, 597, 599, 602, 603]
```

2026-11-01 590 → 2026-12-04 603（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `47b0ac4e300c` · [字段定义](../../DATASET.md)*
