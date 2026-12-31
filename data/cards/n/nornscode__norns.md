# nornscode/norns

⭐ 15 · Elixir · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nornscode/norns) · [官网](https://nornscode.com) · 个人维护

**持久化 agent 的运行时：长时间运行、可中断恢复**

基于 Elixir/BEAM 与 PostgreSQL 的开源 agent 编排运行时。采用 orchestrator/worker 架构：服务端不调用模型、不执行工具，仅维护事件日志、定时器、重试、调度与崩溃恢复；worker 运行在用户自己的基础设施中，通过 WebSocket 出站连接，持有 API key 与工具代码。一次运行可持续数月、等待定时器或人工回复且不占用算力，重启或崩溃后可恢复。提供 Python/TypeScript/Elixir SDK、nornsctl CLI、内置 dashboard 与 OpenAPI 文档，支持自托管或早期访问的托管版 Norns Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久化事件日志：run 可持续数月，等待定时器或人工回复不占算力，崩溃/重启后恢复
- orchestrator/worker 分离：服务端不持 API key，工具在用户自有基础设施执行
- 支持定时、事件、webhook、频道消息触发，以及 agent 间委派、重试与从早前步骤分叉
- Python/TypeScript/Elixir SDK 与内置 runs/tools/workers/keys/costs dashboard

## 适用场景

- 在自有基础设施上编排长周期、可中断恢复的 agent 工作流
- 定时分诊邮件与消息收件箱并等待人工决策后继续执行
- 需要集中管理事件日志、定时器、密钥与成本的多 agent 系统

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Norns is an open-source runtime for persistent agents. It works with any model provider, runs your tools on your ow
> L25: Norns is an orchestrator. It never calls a model or runs a tool. Your workers run in your own infrastructure, conne

## 星数曲线

```mermaid
xychart-beta
    title "nornscode/norns 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 15, 15]
```

2026-12-02 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dae4c7ba759d` · [字段定义](../../DATASET.md)*
