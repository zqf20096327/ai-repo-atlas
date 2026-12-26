# thesysdev/openui

⭐ 25,847 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/thesysdev/openui) · [官网](https://www.openui.com) · 组织维护

**生成式 UI 开源标准：让 LLM 流式输出结构化可交互 UI**

OpenUI 是框架无关的生成式 UI 框架，核心为流式优先的紧凑语言 OpenUI Lang：从组件库生成系统提示词，将模型输出解析为结构化 UI 并随 token 到达渐进渲染。提供 React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose 一方运行时，并可把输出编译为 Slack/Teams/Discord/Telegram/WhatsApp 原生交互消息。React 侧附组件库与聊天界面，经基准测试称比 JSON 少用最高 67% token。MIT 许可，npm/SPM/Gradle/PyPI 多端分发。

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

- OpenUI Lang：为流式输出设计的结构化 UI 生成语言
- 支持 React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose 六端渲染运行时
- 从组件库自动生成模型指令，限定输出到已注册组件
- 将模型输出编译为 Slack/Teams/Discord 等聊天平台原生交互卡片

## 适用场景

- 给 LLM 助手/copilot 生成结构化、可交互的流式界面
- 在 Slack、Teams 等聊天平台以原生卡片回复 agent 输出
- 用 Swift/Compose 在 iOS/Android 渲染同一模型生成的 UI

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L26: OpenUI is a full-stack, framework-agnostic Generative UI framework built around a compact, streaming-first language
> L40: - **OpenUI Lang** - A compact language for structured UI generation designed for streaming output.
> L88: |`@openuidev/langchain`|LangChain and LangGraph agents|Agent transformer and server helpers that stream OpenUI thro

## 星数曲线

```mermaid
xychart-beta
    title "thesysdev/openui 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14493 --> 26879
    line [15525, 15551, 15579, 15597, 15664, 15841, 16545, 17128, 18120, 19181, 20785, 22158, 22541, 22873, 23200, 23460, 23843, 24015, 24303, 24423, 24538, 24636, 24744, 24856, 24992, 25256, 25847]
```

2026-11-27 15,525 → 2026-12-26 25,847（+10,322）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c67fef8af05a` · [字段定义](../../DATASET.md)*
