# TanStack/ai

⭐ 3,461 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/TanStack/ai) · [官网](https://tanstack.com/ai/latest) · 组织维护

**给 TypeScript 开发者的类型安全、多供应商流式 AI SDK**

TanStack AI 是面向前端与全栈开发者的 TypeScript SDK，由可组合的活动与供应商适配器构成，覆盖流式聊天、工具调用、结构化输出、多模态生成、实时语音与 Code Mode 等。核心机制：通过 toolDefinition() 共享类型契约在服务端/客户端运行工具，适配器按活动 tree-shake，支持运行时切换供应商，并提供 React/Solid/Vue/Svelte/Preact 的框架绑定与 OpenTelemetry 可观测。通过 pnpm/npm 安装核心包与按需的适配器/框架包。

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

- 类型安全工具契约 toolDefinition()，服务端与客户端共用输入输出类型
- 17 个官方供应商适配器，按活动 tree-shake、支持运行时切换
- React/Solid/Vue/Svelte/Preact 框架绑定与 headless 客户端
- Code Mode：模型在隔离沙箱中编写并执行 TypeScript 编排工具

## 适用场景

- 在 React/Vue/Svelte 应用里搭流式聊天与工具调用
- 用一个 SDK 接多家模型供应商并可运行时切换
- 构建图像/语音/视频等多模态生成工作流
- 为聊天应用接入 OpenTelemetry 追踪与 devtools 调试

## 场景标签

 · 领域:LLM 基础设施/AI 应用开发框架

## 证据(README 行号)

> L37: Type-safe, provider-agnostic TypeScript SDK for building streaming chat,
> L41: TanStack AI is built from composable activities and provider adapters. Use one
> L182: ## Providers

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fce6fbd393b5` · [字段定义](../../DATASET.md)*
