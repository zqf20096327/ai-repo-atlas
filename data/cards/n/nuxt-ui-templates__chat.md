# nuxt-ui-templates/chat

⭐ 383 · Vue · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nuxt-ui-templates/chat) · [官网](https://chat-template.nuxt.dev) · 组织维护

**基于 Nuxt UI 与 AI SDK 的 AI 聊天机器人应用模板**

一个功能完整的 Nuxt AI 聊天应用模板，内置身份认证（GitHub OAuth）、聊天历史持久化（SQLite/Turso + Drizzle ORM）、可折叠侧边栏、快捷键、明暗模式与命令面板。通过 Vercel AI SDK 与 AI Gateway 实现流式消息、多模型接入、网页搜索工具、语音听写（WebSocket 流式转录）及图表/天气工具调用与富 UI 渲染；文件上传基于 NuxtHub Blob（需登录）。开发用 pnpm 安装依赖并运行迁移，部署支持 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI SDK 驱动的流式 AI 消息，支持思考/推理过程
- 通过 Vercel AI Gateway 接入 Claude、Gemini、GPT 等多模型
- 网页搜索与图表/天气工具调用及富 UI 渲染
- GitHub OAuth 认证与 SQLite/Turso 聊天历史持久化

## 适用场景

- 快速搭建带认证与历史记录的 AI 聊天应用
- 基于 Nuxt 生态开发多模型对话产品原型
- 构建支持文件上传与语音输入的聊天界面

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Full-featured AI Chatbot Nuxt application with authentication, chat history, collapsible sidebar, keyboard shortcuts
> L21: - 🤖 **Multiple model support** — Claude Haiku 5.5, Gemini 3 Flash and GPT-5.6 Luna via Vercel AI Gateway
> L59: This template uses the Vercel AI SDK for streaming AI responses with support for multiple providers through Vercel 

## 星数曲线

```mermaid
xychart-beta
    title "nuxt-ui-templates/chat 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 377 --> 385
    line [379, 378, 380, 379, 380, 382, 383, 384, 383, 383]
```

2026-11-02 379 → 2026-12-05 383（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `a2e945733182` · [字段定义](../../DATASET.md)*
