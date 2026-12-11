# Manevoappraise/TanStack-AI-SDK

⭐ 116 · 推送 2026-12-09 · [GitHub](https://github.com/Manevoappraise/TanStack-AI-SDK) · 组织维护

**TypeScript 开发者构建流式聊天、Agent 与多模态应用的 SDK**

面向 TypeScript 开发者的类型安全、provider 无关的 AI SDK：以 provider 适配器与 activity 的组合方式提供流式聊天、类型安全工具调用、结构化输出、多模态内容与生成、实时语音、隔离沙箱中执行 TypeScript 的 Code Mode，以及消息/用量/OpenTelemetry 的可观测性。按框架提供 React/Solid/Vue/Svelte/Preact 客户端与 headless 聊天 UI 组件，适配器按 activity tree-shake 并支持运行时切换，附带面向 Claude Code/Cursor 等 agent 的技能安装命令。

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

- provider 适配器按 activity tree-shake，支持运行时切换
- 共享工具定义：输入输出类型声明一次，服务端/客户端分别实现
- 结构化输出支持 JSON Schema、Zod、ArkType、Valibot
- 覆盖 React/Solid/Vue/Svelte/Preact 的客户端包与 headless 聊天组件

## 适用场景

- 在 React/Vue/Svelte 应用中接入多 provider 的流式聊天
- 构建带工具调用与审批流的 agent
- 生成图像、音频、视频等多模态内容
- 让模型在沙箱中写并执行 TypeScript 来编排工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: TanStack AI is a type-safe, provider-agnostic TypeScript SDK for developers building streaming chat, tool-calling ag
> L84: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "Manevoappraise/TanStack-AI-SDK 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 115 --> 117
    line [116, 116]
```

2026-12-10 116 → 2026-12-11 116（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9e2f4bb88fe3` · [字段定义](../../DATASET.md)*
