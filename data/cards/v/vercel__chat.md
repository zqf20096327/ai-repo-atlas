# vercel/chat

⭐ 2,535 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vercel/chat) · [官网](https://chat-sdk.dev/) · 组织维护

**为开发者提供跨 Slack/Teams/Discord 等平台的聊天机器人构建 SDK**

统一的 TypeScript SDK，用于在 Slack、Microsoft Teams、Google Chat、Discord、Telegram、WhatsApp 等平台构建聊天机器人，一次编写逻辑、多平台部署。通过适配器体系接入各平台，官方维护 @chat-adapter/catalog 适配器目录；事件处理覆盖提及、消息、按钮、斜杠命令、模态框等；支持 LLM 响应流式输出（Slack 原生流式、Telegram 草稿预览、post+edit 回退）；内置 Redis 状态管理与 OpenTelemetry 可观测性。提供 create-chat-sdk CLI 脚手架生成 Next.js 应用。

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

- 统一 TypeScript SDK 一次编写、多平台部署（9+ 平台适配器）
- JSX 交互卡片（Block Kit、Adaptive Cards、Google Chat Cards）
- AI 流式输出：Slack 原生流式、Telegram 草稿预览、post+edit 回退
- OpenTelemetry 链路追踪与延迟/错误指标

## 适用场景

- 为 Slack 和 Teams 等平台开发统一的客服或内部机器人
- 在聊天平台中接入 LLM 流式回答
- 为多个聊天渠道维护一套共享状态的 bot 代码

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: Unified TypeScript SDK for building chat bots across Slack, Microsoft Teams, Google Chat, Discord, Telegram, GitHub,
> L78: - **AI streaming** — stream LLM responses with native Slack streaming, Telegram private chat draft previews, and po

## 星数曲线

```mermaid
xychart-beta
    title "vercel/chat 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2480 --> 2540
    line [2485, 2487, 2490, 2492, 2494, 2495, 2500, 2502, 2504, 2507, 2510, 2511, 2514, 2517, 2520, 2521, 2522, 2523, 2524, 2527, 2528, 2531, 2533, 2535, 2535]
```

2026-11-22 2,485 → 2026-12-21 2,535（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ead36bbca07e` · [字段定义](../../DATASET.md)*
