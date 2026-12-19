# vercel/chat

⭐ 2,533 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vercel/chat) · [官网](https://chat-sdk.dev/) · 组织维护

**给开发者统一接入 Slack/Teams 等多平台聊天机器人与 Agent 的 TypeScript SDK**

面向 TypeScript 开发者的统一聊天层：一套 bot 逻辑通过适配器部署到 Slack、Microsoft Teams、Google Chat、Discord、Telegram、WhatsApp 等平台。机制上按平台拆分 @chat-adapter 包，提供事件处理、JSX 交互卡片、模态、斜杠命令、文件上传与消息重叠策略；AI 流式输出支持 Slack 原生流式、Telegram 草稿预览及 post+edit 回退；可选 OpenTelemetry 做延迟/错误/丢消息追踪；附带 create-chat-sdk CLI 脚手架与适配器目录包。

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

- 一套 bot 逻辑经适配器部署到 Slack、Teams、Google Chat、Discord、Telegram、WhatsApp 等多平台
- AI 流式输出：Slack 原生流式、Telegram 私聊草稿预览、post+edit 回退
- JSX 卡片（Block Kit/Adaptive Cards/Google Chat Cards）、模态与斜杠命令等事件处理
- 可选 OpenTelemetry 集成，追踪 webhook 到回复的链路与指标

## 适用场景

- 用同一套代码把客服机器人发布到多个聊天平台
- 在 Slack/Teams 等渠道内以流式方式接入 LLM 回复
- 用 CLI 快速生成 Next.js 机器人项目骨架
- 为机器人加按钮、表单模态和斜杠命令交互

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Unified TypeScript SDK for building chat bots across Slack, Microsoft Teams, Google Chat, Discord, Telegram, GitHub,
> L82: - **AI streaming** — stream LLM responses with native Slack streaming, Telegram private chat draft previews, and po

## 星数曲线

```mermaid
xychart-beta
    title "vercel/chat 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2477 --> 2538
    line [2482, 2485, 2487, 2490, 2492, 2494, 2495, 2500, 2502, 2504, 2507, 2510, 2511, 2514, 2517, 2520, 2521, 2522, 2523, 2524, 2527, 2528, 2531, 2533]
```

2026-11-20 2,482 → 2026-12-19 2,533（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a3145ffe3e3b` · [字段定义](../../DATASET.md)*
