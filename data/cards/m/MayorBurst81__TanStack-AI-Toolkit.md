# MayorBurst81/TanStack-AI-Toolkit

⭐ 116 · 推送 2026-12-09 · [GitHub](https://github.com/MayorBurst81/TanStack-AI-Toolkit) · 组织维护

**给 TypeScript 开发者的类型安全流式聊天与工具调用 SDK**

TanStack AI 为 TypeScript 开发者提供 provider-agnostic 的 SDK，覆盖流式聊天、类型安全工具定义、结构化输出与多模态应用。按需安装核心包与 provider 适配器（OpenAI/Anthropic/Gemini/Ollama 等），并提供 React/Solid/Vue/Svelte/Preact 的客户端绑定与 headless UI 组件；支持 Code Mode 沙箱 agent、OpenTelemetry 观测、Claude Code/Cursor 技能安装，适配器按 activity tree-shake。安装通过 npm/pnpm 包管理器完成。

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

- 类型安全工具定义在服务端与客户端间共享输入输出类型
- 支持 JSON Schema、Zod、ArkType、Valibot 的结构化输出
- 多 provider 适配器可运行时切换，按 activity tree-shake
- React/Solid/Vue/Svelte/Preact 框架客户端与 headless 聊天 UI

## 适用场景

- 在 React/Vue/Svelte 应用中构建流式聊天界面
- 用 Zod 定义类型安全工具并让模型调用
- 通过 Ollama 适配器在本地模型上运行聊天
- 构建图像/语音/视频等多模态生成工作流

## 场景标签

`Agent 框架` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L9: TanStack AI gives TypeScript developers a type-safe, provider-agnostic SDK for streaming chat, tool-calling agents, 
> L82: Use one provider or switch adapters at runtime. Adapters are tree-shakeable by activity, so an app can import only 

## 星数曲线

```mermaid
xychart-beta
    title "MayorBurst81/TanStack-AI-Toolkit 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 115 --> 117
    line [116, 116]
```

2026-12-10 116 → 2026-12-11 116（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `183911fbaba0` · [字段定义](../../DATASET.md)*
