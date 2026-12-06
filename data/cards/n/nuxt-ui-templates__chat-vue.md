# nuxt-ui-templates/chat-vue

⭐ 103 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/nuxt-ui-templates/chat-vue) · [官网](https://chat-vue-template.nuxt.dev) · 组织维护

**给 Vue 开发者的 Nuxt UI AI 聊天应用模板**

基于 Nuxt UI、Vercel AI SDK、Vite 与 Nitro 的 Vue AI 聊天模板：提供流式消息输出（含思考/推理内容）、多模型接入、网页搜索工具、语音听写转录、图表与天气工具调用渲染、GitHub OAuth 认证、聊天历史持久化（SQLite/Turso + Drizzle ORM）与 Markdown 渲染。通过 npm create 命令一键创建，pnpm 管理依赖与数据库迁移，可部署到 Vercel，生产环境需配置 AI Gateway API key。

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

- AI SDK 驱动的流式消息，支持 thinking/reasoning 输出
- 经 Vercel AI Gateway 接入 Claude、Gemini、GPT 等多模型
- WebSocket 实时转写的语音听写与工具调用富 UI 渲染
- GitHub OAuth 认证 + Drizzle ORM 聊天历史持久化

## 适用场景

- 快速启动一个带登录与聊天记录的 Vue 聊天应用
- 以模板为基础接入多家模型的流式对话能力
- 部署到 Vercel 并配置 Turso 数据库上线

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: Full-featured AI Chatbot Vue application with authentication, chat history, collapsible sidebar, keyboard shortcuts,
> L59: This template uses the Vercel AI SDK for streaming AI responses with support for multiple providers through Vercel 

## 星数曲线

```mermaid
xychart-beta
    title "nuxt-ui-templates/chat-vue 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-22", "2026-11-27", "2026-12-03", "2026-12-06"]
    y-axis "stars" 100 --> 104
    line [102, 101, 102, 103, 103]
```

2026-11-06 102 → 2026-12-06 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `72ffb08842ef` · [字段定义](../../DATASET.md)*
