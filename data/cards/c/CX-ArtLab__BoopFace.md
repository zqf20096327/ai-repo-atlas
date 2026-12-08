# CX-ArtLab/BoopFace

⭐ 248 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CX-ArtLab/BoopFace) · [官网](https://boopface.com) · 组织维护 · 中文 README

**为 AI 机器人提供可表达情绪状态的机器人头像组件**

BoopFace 是一个以 SVG 与原生 JavaScript 构建的 Web Component 机器人头像组件，零运行时依赖，用于为聊天助手、编码 agent、桌面伴侣等界面提供表情与状态反馈。提供 30+ 种表情（等待、思考、成功、失败、语音监听/播报等），支持 2D/3D 两种视图与 188 个皮肤；AI 流事件（AG-UI、OpenAI、Anthropic Messages、Vercel AI SDK）可通过 connectAgent() 直接驱动表情切换，语音对话提供配套表情组合。嵌入式版本可在 ESP32/STM32/Raspberry Pi Pico 板载屏幕运行。lite 构建约 92 KB，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 种表情覆盖 agent 全部状态（等待/思考/成功/失败/语音）
- connectAgent() 接入 AG-UI、OpenAI、Anthropic Messages、Vercel AI SDK 流事件
- 188 个皮肤、17 个系列，2D/3D 双视图，零运行时依赖
- BoopFace Embedded 在 ESP32/STM32/Raspberry Pi Pico 板载屏幕运行

## 适用场景

- 给聊天机器人或 AI 助手界面添加状态表情
- 语音对话中显示监听/思考/播报状态
- 在嵌入式设备屏幕上呈现机器人表情
- 为桌面伴侣、虚拟宠物类应用提供头像

## 场景标签

 · 领域:前端组件/AI 应用界面

## 证据(README 行号)

> L13: BoopFace is a lightweight, expressive robot avatar component for AI bots, agents and interactive apps. Thinking, wa
> L210: Hand the stream your AI SDK gives you to `connectAgent()`, and the avatar shows thinking, tool calls, replying, do
> L221: Supports AG-UI, OpenAI (Responses, Realtime, Chat Completions), Anthropic Messages, the Vercel AI SDK and `useChat

## 星数曲线

```mermaid
xychart-beta
    title "CX-ArtLab/BoopFace 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 60 --> 265
    line [77, 83, 87, 88, 154, 162, 168, 178, 188, 199, 205, 208, 209, 210, 214, 223, 227, 231, 235, 244, 245, 246, 248, 248]
```

2026-11-08 77 → 2026-12-08 248（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6c7acf0dffbe` · [字段定义](../../DATASET.md)*
