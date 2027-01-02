# TanStack/ai

⭐ 3,459 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/TanStack/ai) · [官网](https://tanstack.com/ai/latest) · 组织维护

**TypeScript 类型安全多供应商 AI SDK：构建流式聊天/工具调用应用**

TanStack AI 是面向 TypeScript 的 provider-agnostic SDK，覆盖流式聊天、工具调用 agent、结构化输出、实时语音、媒体生成与多模态应用。架构由可组合的 activity 与 provider adapter 组成，按 activity tree-shake 引入；官方适配器覆盖 OpenRouter、OpenAI、Anthropic、Gemini、Vertex、Ollama、Grok、Groq、ElevenLabs 等，并随提供 React/Solid/Vue/Svelte/Preact 框架包与 headless 客户端。附 OpenTelemetry 追踪、middleware、devtools 与面向 coding agent 的技能安装入口。通过 pnpm/npm 安装各包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型安全 toolDefinition() 契约，同一工具可挂服务端或客户端实现
- 17 个官方 provider 适配器，支持运行时切换与按 activity tree-shaking
- 结构化输出支持 JSON Schema/Zod/ArkType/Valibot
- Code Mode：模型在隔离沙箱内写并执行 TypeScript 编排工具

## 适用场景

- 在 React/Vue/Svelte 应用中接入流式聊天与工具调用
- 通过 OpenRouter 单一 API key 调用 300+ 模型并按请求跟踪成本
- 构建实时语音对话或多模态生成工作流
- 为团队项目安装 agent skills 让编码代理使用该 SDK

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: Type-safe, provider-agnostic TypeScript SDK for building streaming chat,
> L41: TanStack AI is built from composable activities and provider adapters. Use one
> L186: |Package|Use it for|

## 星数曲线

```mermaid
xychart-beta
    title "TanStack/ai 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3399 --> 3464
    line [3404, 3408, 3411, 3412, 3415, 3423, 3424, 3426, 3427, 3430, 3432, 3435, 3436, 3438, 3439, 3443, 3445, 3447, 3449, 3450, 3451, 3457, 3458, 3459, 3459]
```

2026-12-04 3,404 → 2027-01-02 3,459（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f5947993b7d1` · [字段定义](../../DATASET.md)*
