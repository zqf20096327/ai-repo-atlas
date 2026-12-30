# mergecrew/mergecrew

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/mergecrew/mergecrew) · 组织维护

**自托管 AI agent 团队平台：按计划为仓库写 PR，人工审批后才上生产**

Mergecrew 是一个可自托管的开源 agentic SDLC 平台：用户接入 GitHub 仓库、提供 LLM key 与开发环境后，它按日程自主运行 planner/coder/reviewer 三个 agent，从 backlog 取任务、打开 PR 并部署到 dev 环境；晋升到生产必须人工审批。内置护栏：月度消费上限、暂停按钮、爆炸半径限制与风险分门槛。每次运行输出可读的过程记录（计划、diff、审查、成本）。技术栈为 NestJS + Next.js + Postgres（行级安全多租户）+ Redis/BullMQ，agent 基于 LangGraph.js 构建，步骤在沙箱容器中执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- planner/coder/reviewer 多 agent 流水线按日程自动运行并产出 PR
- 生产部署前的人工审批门与风险分门槛
- 护栏机制：月度消费上限、暂停、爆炸半径限制、回滚
- 支持 Anthropic/OpenAI/Bedrock/Ollama 模型与自带 runner

## 适用场景

- 让 agent 团队每天从 backlog 自动领任务提交 PR
- 对 agent 产出的代码保持人工生产审批控制
- 自托管一套带消费限额的 AI 编码流程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A crew of AI agents that works on your repo every day — plans, codes, reviews, deploys to dev — and waits for you 
> L15: Mergecrew is open source and self-hostable. You connect a GitHub repo, give it an LLM key and a dev environment, an

## 星数曲线

```mermaid
xychart-beta
    title "mergecrew/mergecrew 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-30"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-01 10 → 2026-12-30 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `342100b42d29` · [字段定义](../../DATASET.md)*
