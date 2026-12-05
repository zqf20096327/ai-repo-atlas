# teros-hq/teros

⭐ 103 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/teros-hq/teros) · [官网](https://teros.ai) · 组织维护

**给开发者的自托管 AI agent 操作系统：构建并运行带工具的智能体**

以 TypeScript/Node.js 与 MongoDB 构建的 fair source 平台（FSL-1.1，每次发布两年后转为 Apache 2.0），用于构建和运行具备工具调用能力的 AI agent。agent 持久化、可配置系统提示与 LLM 提供方；工具系统称为 MCA，内置 43 个（Gmail、GitHub、Notion、Playwright 等），提供 MCA SDK 供自行开发新工具；支持多 agent 协作的 Workspace 与看板任务管理。需 Docker 与 Docker Compose 部署，前端为 React Native/Expo 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个内置 MCA 工具包覆盖生产力、开发、AI 与媒体、平台、集成五类
- 支持多 LLM 提供方（Anthropic、OpenAI、OpenRouter、Ollama 本地、智谱、xAI 等），每个 agent 可用不同模型
- 提供 MCA SDK，通过 manifest.json 与 tools.json 定义新工具
- Workspace 支持多 agent 共享上下文与看板任务管理

## 适用场景

- 搭建可调用邮件、日历、GitHub 等服务的持久化 AI 助手
- 本地部署多 agent 协作的工作台并做任务看板管理
- 通过 MCA SDK 为 agent 开发自定义工具

## 场景标签

`多智能体` `Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L36: Teros is a fair source platform for building and running **AI agents with real tool capabilities**. Think of it as 
> L55: ### 🧠 Providers
> L56: LLM backends. Teros supports Anthropic, OpenAI, OpenRouter, Ollama (local), Zhipu, and OAuth-based providers like C

## 星数曲线

```mermaid
xychart-beta
    title "teros-hq/teros 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 61 --> 106
    line [64, 65, 66, 67, 68, 71, 78, 79, 81, 87, 93, 103]
```

2026-11-02 64 → 2026-12-05 103（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9ee8603a10d3` · [字段定义](../../DATASET.md)*
