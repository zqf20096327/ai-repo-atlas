# codercops/chatcops

⭐ 15 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/codercops/chatcops) · [官网](https://chat.codercops.com) · 组织维护

**给开发者的可嵌入 AI 聊天挂件：一段 script 接入任意网站**

由 @chatcops/widget、@chatcops/core、@chatcops/server 三个 npm 包组成的嵌入式聊天组件方案：网站通过一个 script 标签加载挂件（Shadow DOM 隔离，加载器小于 5 kB gzip），服务端以 Express 中间件或 Vercel/Cloudflare 适配器对接。核心包提供 AI 提供商抽象、工具、知识库与 i18n，支持 Claude/OpenAI/Gemini 单配置切换、SSE 流式输出、线索采集（含 webhook）、会话持久化与统计。MIT 许可，维护方声明不出售托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 script 标签嵌入，Shadow DOM 隔离、加载器小于 5 kB gzip，聊天面板按需加载
- 多提供商抽象：Claude/OpenAI/Gemini 单配置切换，SSE 流式输出
- 内置线索采集工具（webhook）、知识库（文本块/FAQ 对）、会话持久化与统计
- 提供 Express、Vercel、Cloudflare Workers 三种服务端适配器

## 适用场景

- 给自己的网站快速挂一个 AI 客服/助手入口
- 在聊天中采集访客联系信息并推送到 webhook
- 用 FAQ/文本块做站点知识的上下文问答
- 把聊天后端部署到 Express/Vercel/Cloudflare Workers

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: Universal, embeddable AI chatbot widget. Add an AI assistant to any website with a single `<script>` tag.
> L44: - **Multi-provider** - Claude, OpenAI, Gemini. Switch with one config change.
> L59: |`@chatcops/core`|AI provider abstraction, tools, knowledge base, i18n|

## 星数曲线

```mermaid
xychart-beta
    title "codercops/chatcops 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0f6dba3c4f14` · [字段定义](../../DATASET.md)*
