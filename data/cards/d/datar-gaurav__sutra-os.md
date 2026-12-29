# datar-gaurav/sutra-os

⭐ 10 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/datar-gaurav/sutra-os) · 个人维护

**开源自托管的多智能体编排平台：协作、工作流与人审治理**

Sutra 是一个全栈多智能体编排平台：每个 agent 具备角色、工具、记忆与目标，可进行头脑风暴、辩论、评审等多 agent 讨论；提供拖拽式可视化工作流（9+ 节点类型）、三级记忆体系（核心/召回/归档）与向量检索的 RAG 知识库。治理方面通过审批队列、风险等级与预算控制实现 human-in-the-loop。技术栈为 FastAPI + LangChain/LangGraph + PostgreSQL/pgvector + Next.js 14，部署依赖 Docker、PostgreSQL 与 Redis，首个注册用户为 owner，之后默认关闭注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 结构化讨论（brainstorm/debate/review/standup/retro）
- 拖拽式工作流构建器，含审批门节点
- 30+ 内置工具（GitHub、邮件、网页抓取、RAG、Slack 等）
- 三级记忆 + 向量检索的知识库，支持本地 Ollama 与多家云 LLM

## 适用场景

- 搭建需要多人审批把关的自动化 agent 团队
- 用可视化工作流编排多步骤 LLM 任务
- 自托管部署并接入本地模型运行 agent
- 为 agent 建立文档知识库与长期记忆

## 场景标签

`多智能体` `Agent 框架` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source AI agent orchestration platform.** Create autonomous organizations where AI agents collaborate, debate
> L13: Sutra is a full-stack platform for building and managing teams of AI agents. Each agent has a role, tools, memory, 
> L142: |Agent framework|LangChain, LangGraph (ReAct agents)|

## 星数曲线

```mermaid
xychart-beta
    title "datar-gaurav/sutra-os 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-29 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3bc7a0bf1c9f` · [字段定义](../../DATASET.md)*
