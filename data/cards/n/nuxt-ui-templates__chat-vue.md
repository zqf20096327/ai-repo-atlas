# nuxt-ui-templates/chat-vue

⭐ 103 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/nuxt-ui-templates/chat-vue) · [官网](https://chat-vue-template.nuxt.dev) · 组织维护

**Vue AI 聊天机器人应用模板，开箱即用**

基于 Nuxt UI、Vercel AI SDK、Vite 与 Nitro 构建的 Vue 聊天应用模板，提供鉴权、聊天历史、可折叠侧栏、键盘快捷键、明暗模式与命令面板等功能。AI 部分通过 Vercel AI Gateway 接入多家模型，支持流式输出与思考过程展示、内建供应商工具的网络搜索、WebSocket 实时语音转写，以及图表与天气的工具调用富 UI 渲染。数据经 Drizzle ORM 持久化到 SQLite（生产环境为 Turso），鉴权走 GitHub OAuth。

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

- AI SDK 驱动的流式消息，支持 thinking/reasoning 展示
- 经 Vercel AI Gateway 接入 Claude、Gemini、GPT 多模型
- 语音听写：WebSocket 实时转写经 AI Gateway 传输
- GitHub OAuth 鉴权与 SQLite/Turso + Drizzle 聊天历史持久化

## 适用场景

- 快速启动一个功能完整的 Vue AI 聊天应用项目
- 在 Vercel 上部署自有品牌的聊天机器人
- 作为学习 AI SDK 与 Nitro 集成的起点工程

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: Full-featured AI Chatbot Vue application with authentication, chat history, collapsible sidebar, keyboard shortcuts,
> L22: - 🤖 **Multiple model support** — Claude Haiku 5.5, Gemini 3 Flash and GPT-5.6 Luna via Vercel AI Gateway

## 星数曲线

```mermaid
xychart-beta
    title "nuxt-ui-templates/chat-vue 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-22", "2026-11-27", "2026-12-03", "2026-12-04"]
    y-axis "stars" 100 --> 104
    line [102, 101, 102, 103, 103]
```

2026-11-01 102 → 2026-12-04 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3456bb679a67` · [字段定义](../../DATASET.md)*
