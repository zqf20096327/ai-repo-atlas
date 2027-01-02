# thesysdev/openui

⭐ 29,118 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/thesysdev/openui) · [官网](https://www.openui.com) · 组织维护

**给开发者的生成式 UI 开放标准框架：流式渲染模型产出的结构化界面**

OpenUI 围绕自有的紧凑流式语言 OpenUI Lang 构建，用于把 LLM 输出渲染为结构化交互界面而非纯文本。工作流程：从组件库生成 system prompt，发给模型，流式解析输出并渐进渲染。提供 React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose 第一方运行时，以及编译到 Slack/Teams/Discord/Telegram/WhatsApp 原生消息的 channels 包。附 token 效率基准（对比两种 JSON 流式格式省约 52%），提供 CLI 脚手架、Playground 与面向 AI 编码助手的 Agent Skill。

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

- OpenUI Lang：面向流式输出的紧凑 UI 生成语言，附 token 基准数据
- 六个前端/移动端运行时加聊天平台消息编译
- 从组件库自动生成 system prompt 与 JSON schema 的 CLI
- 面向 AI 编码助手的 Agent Skill（Claude Code/Cursor 等）

## 适用场景

- 为 LLM 助手/ copilot 渲染流式结构化界面
- 在 Slack/Teams/WhatsApp 中以原生交互卡片回复用户
- 限制模型只能生成已注册组件的可控 UI

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: OpenUI is a full-stack, framework-agnostic Generative UI framework built around a compact, streaming-first language
> L60:     A["Component Library"] --> B["System Prompt"]
> L80: |`@openuidev/langchain`|LangChain and LangGraph agents|Agent transformer and server helpers that stream OpenUI thro

## 星数曲线

```mermaid
xychart-beta
    title "thesysdev/openui 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15288 --> 30375
    line [16545, 17128, 18120, 19181, 20785, 22158, 22541, 22873, 23200, 23460, 23843, 24015, 24303, 24423, 24538, 24636, 24744, 24856, 24992, 25256, 25847, 26638, 27292, 28424, 28781, 29118, 29118]
```

2026-12-04 16,545 → 2027-01-02 29,118（+12,573）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `61b482f0dadb` · [字段定义](../../DATASET.md)*
