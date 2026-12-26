# quests-org/quests

⭐ 470 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/quests-org/quests) · [官网](https://quests.dev) · 组织维护

**用任意 LLM 在本地构建并运行应用的开源桌面应用构建器**

Quests 是开源的 app builder，在用户本机上构建并运行应用，可接入任意 LLM。采用 BYOK 模式，用户自带 API key，一切在本地运行。Electron 桌面应用，monorepo 结构包含桌面端、核心 AI agent 工作区、本地 AI 网关与用户应用的控制平面注入层。内置版本控制、多项目并行、评测对比、模板发现页与可导出的全栈应用。注意：项目已停止更新，团队转向新应用 Instrument，但仓库仍保持开源可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 OpenAI、Anthropic、Google、Ollama 等 20+ 提供商，支持自定义 OpenAI 兼容提供商
- 桌面应用本地构建与运行全栈应用，支持多项目并行
- 内置版本控制、模型输出评测对比与开源模板发现页
- 本地 AI 网关同时服务编码 agent 与用户构建的应用

## 适用场景

- 用自己的 LLM API key 在本地生成并运行全栈应用
- 对比多个模型对同一提示词的输出效果
- 从开源模板起步快速搭建 React/Angular/Svelte 等项目

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17:  The open-source app builder that builds and runs apps on your computer using any LLM.
> L23: - 🔗 Bring your own key (BYOK) - OpenAI, Anthropic, Google, OpenRouter, Mistral, Groq, xAI, DeepSeek, Ollama, and 20
> L50: - **@quests/ai-gateway** - Local AI gateway for the coding agent and user-built apps

## 星数曲线

```mermaid
xychart-beta
    title "quests-org/quests 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-21", "2026-12-26"]
    y-axis "stars" 467 --> 472
    line [468, 469, 470, 471, 470, 470]
```

2026-11-27 468 → 2026-12-26 470（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bf85b06cb580` · [字段定义](../../DATASET.md)*
