# teros-hq/teros

⭐ 134 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/teros-hq/teros) · [官网](https://teros.ai) · 组织维护

**自托管的 AI agent 操作系统：构建、运行并扩展带工具能力的 agent**

以 fair source（AGPL v3）许可发布的平台，用于构建和运行可持久化、多工具、自主执行的 AI agent。核心机制包括：带个性、记忆与工具的 Agent，名为 MCA（Model Context Apps）的工具系统（内置 70+ 应用，覆盖邮件/日历/GitHub/部署等），多 agent 协作的 Workspaces，以及可按 agent 配置的 LLM 后端（Anthropic/OpenAI/Gemini/Ollama 等及任意 OpenAI 兼容端点）。技术栈为 TypeScript + Node.js + MongoDB + React Native/Expo，通过 Docker Compose 自托管，每 24 小时发送一次可关闭的遥测报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCA 工具系统开箱内置 70+ 应用，可自行构建扩展
- 多 agent Workspaces 共享上下文与 Tasks 列表
- 支持多家 LLM 提供商及任意 OpenAI 兼容端点，每个 agent 可配不同模型
- 内置本地 Whisper 与 Qdrant，端口冲突自动协商迁移

## 适用场景

- 搭建可自主执行任务的私人 AI 助手（邮件、日历、代码、部署）
- 为团队自托管多 agent 协作工作区
- 通过本地 Ollama 或自建 vLLM 端点运行本地模型的 agent 平台

## 场景标签

`AI 助手` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L35: Teros is a fair source platform for building and running **AI agents with real tool capabilities**. Think of it as 
> L55: LLM backends. Teros supports Anthropic, OpenAI, Google Gemini, OpenRouter, Ollama (local and cloud), Zhipu, MiniMax
> L49: The tool system, called **Agent Apps** in the app (MCAs, Model Context Apps, in the code). An MCA is a self-contain

## 星数曲线

```mermaid
xychart-beta
    title "teros-hq/teros 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 60 --> 140
    line [66, 67, 68, 71, 78, 79, 81, 87, 93, 103, 104, 106, 110, 120, 125, 126, 129, 132, 134]
```

2026-11-18 66 → 2026-12-17 134（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f67ea1cb56d2` · [字段定义](../../DATASET.md)*
