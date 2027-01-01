# Manevoappraise/TanStack-AI-SDK

⭐ 73 · 推送 2026-12-22 · [GitHub](https://github.com/Manevoappraise/TanStack-AI-SDK) · 组织维护

**给 TypeScript 开发者的类型安全、可切换供应商的流式 AI 应用 SDK**

面向前端/全栈开发者的 TypeScript SDK，核心机制是按活动（activity）树摇的供应商适配器体系：聊天、图像、语音、视频等活动可单独引入，并支持运行时切换供应商。提供流式聊天（SSE）、类型安全工具定义与审批流、结构化输出（JSON Schema/Zod/ArkType/Valibot）、多模态内容处理、实时语音会话、沙箱内执行 TypeScript 的 Code Mode，以及基于 OpenTelemetry 的可观测性。附带 React/Solid/Vue/Svelte/Preact 客户端包与 headless UI 组件。安装通过 pnpm/npm 完成，核心包与所用适配器分别引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 供应商适配器按活动 tree-shakeable，支持运行时切换
- 类型安全工具定义共享输入/输出 schema，含审批流与惰性工具发现
- 结构化输出支持 JSON Schema、Zod、ArkType、Valibot
- 提供 React/Solid/Vue/Svelte/Preact 客户端与 headless 聊天 UI 组件

## 适用场景

- 在 React/Vue/Svelte 应用中搭建流式聊天与 agent 界面
- 通过统一适配器接入 OpenAI/Claude/Gemini/Ollama 等多家模型
- 用类型安全工具与结构化输出构建 tool-calling agent
- 接入实时语音对话与图像/音频/视频生成能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: TanStack AI is a type-safe, provider-agnostic TypeScript SDK for developers building streaming chat, tool-calling ag
> L86: Adapters are tree-shakeable by activity: import the activities your application uses, such as `openaiText`, `openai

## 星数曲线

```mermaid
xychart-beta
    title "Manevoappraise/TanStack-AI-SDK 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 69 --> 120
    line [116, 75, 73, 73]
```

2026-12-10 116 → 2027-01-01 73（-43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b3b2b0b1122f` · [字段定义](../../DATASET.md)*
