# vercel/chat

⭐ 2,522 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/vercel/chat) · [官网](https://chat-sdk.dev/) · 组织维护

**给开发者一次编写、多平台部署聊天机器人的 TS SDK**

统一的 TypeScript SDK，用于在 Slack、Microsoft Teams、Google Chat、Discord、Telegram、WhatsApp、Linear 等平台构建聊天机器人与 agent，机器人逻辑写一次即可部署到多个平台。提供事件处理、LLM 流式响应输出、JSX 交互卡片、模态框、斜杠命令、文件上传等能力；配套 create-chat-sdk CLI 脚手架生成 Next.js 应用，@chat-adapter/catalog 提供适配器目录数据，官方与社区适配器在 chat-sdk.dev 上分发。MIT 许可。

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

- 统一 SDK 覆盖 Slack/Teams/Google Chat/Discord/Telegram 等 9+ 平台
- AI 流式响应：Slack 原生流式、Telegram 草稿预览、post+edit 回退
- create-chat-sdk CLI 脚手架生成配置、webhook 路由与依赖
- 适配器目录包列出各适配器的 npm 包、维护者与环境变量

## 适用场景

- 为团队协作平台（Slack/Teams）接入统一的聊天机器人
- 把同一个 bot 逻辑同时部署到多个聊天平台
- 构建带流式 LLM 输出的 AI agent 并投放到聊天渠道

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Unified TypeScript SDK for building chat bots across Slack, Microsoft Teams, Google Chat, Discord, Telegram, GitHub,
> L65: - **AI streaming** — stream LLM responses with native Slack streaming, Telegram private chat draft previews, and po
> L76: ## AI Coding Agents

## 星数曲线

```mermaid
xychart-beta
    title "vercel/chat 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2473 --> 2525
    line [2477, 2479, 2480, 2482, 2485, 2487, 2490, 2492, 2494, 2495, 2500, 2502, 2504, 2507, 2510, 2511, 2514, 2517, 2520, 2521]
```

2026-11-13 2,477 → 2026-12-12 2,521（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ec722304e729` · [字段定义](../../DATASET.md)*
