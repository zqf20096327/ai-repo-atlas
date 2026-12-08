# thesysdev/openui

⭐ 20,785 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/thesysdev/openui) · [官网](https://www.openui.com) · 组织维护

**生成式 UI 开源标准：让 LLM 输出流式渲染为交互界面**

OpenUI 是一个全栈、框架无关的生成式 UI 框架，核心是流式优先的紧凑语言 OpenUI Lang：从组件库生成系统提示词，模型流式输出结构化 UI，由渲染器逐步渲染。官方提供 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 一方运行时，@openuidev/channels 可将输出编译为 Slack、Teams、Discord、Telegram、WhatsApp 原生交互消息。自带组件库（图表/表单/表格）与聊天界面，声明比 JSON 少用最高 67% token，附基准测试复现步骤。MIT 许可，npm CLI 脚手架创建应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenUI Lang 流式 UI 语言，声明较 JSON 少用最高 67% token（附 benchmark）
- 支持 React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose 六方运行时
- 将模型输出编译为 Slack/Teams/Discord/Telegram/WhatsApp 原生交互消息
- 从自有组件库生成系统提示词与 JSON schema

## 适用场景

- 为 AI 助手/copilot 构建流式生成的交互界面
- 在 Slack/Teams 等聊天平台以原生卡片回复用户
- 用自有组件库约束模型可生成的 UI 范围

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: OpenUI is a full-stack, framework-agnostic Generative UI framework built around a compact, streaming-first language
> L80: |`@openuidev/langchain`|LangChain and LangGraph agents|Agent transformer and server helpers that stream OpenUI thro

## 星数曲线

```mermaid
xychart-beta
    title "thesysdev/openui 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14548 --> 19602
    line [14969, 15058, 15093, 15166, 15189, 15215, 15236, 15276, 15305, 15325, 15354, 15375, 15394, 15433, 15464, 15503, 15525, 15551, 15579, 15597, 15664, 15841, 16545, 17128, 18120, 19181, 19181]
```

2026-11-08 14,969 → 2026-12-08 19,181（+4,212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `05c884199b51` · [字段定义](../../DATASET.md)*
