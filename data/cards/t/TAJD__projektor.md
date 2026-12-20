# TAJD/projektor

⭐ 70 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/TAJD/projektor) · [官网](https://projektor-demo.tajdickson.workers.dev) · 个人维护

**面向 AI agent 与人类的自托管 issue 跟踪与 wiki**

部署在 Cloudflare Workers（Hono、D1、KV、R2）上的 issue 跟踪器与 wiki，将 133 个 MCP 工具（26 个域）暴露给 agent，由 agent 自行提交、流转和记录工作。工作图内置 issue 租约与文件声明机制，冲突被记录为事件日志并呈现为代码热力图。Web 端提供 backlog、kanban、epics、sprints、全文检索 wiki、流程指标与反馈组件，需部署到用户自己的 Cloudflare 账户，并建议前置 Cloudflare Access 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 133 个 MCP 工具覆盖 26 个域，agent 可直接操作任务
- issue 租约与文件声明内建于 schema，支持多 agent 协调
- 冲突事件日志与代码热力图
- 单 Worker 部署，无服务器无容器

## 适用场景

- 多个 AI agent 协作认领与协调任务
- 替代传统 issue 跟踪器并同时记录文档
- 无头 agent 通过 API token 接入工作流

## 场景标签

 · 领域:开发协作工具/AI agent 基础设施

## 证据(README 行号)

> L18: and record work. It is an issue tracker and wiki with everything exposed over MCP
> L20: the agent files, moves and documents the work itself. It runs as one Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "TAJD/projektor 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-12-19 70 → 2026-12-20 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ec43291c78a4` · [字段定义](../../DATASET.md)*
