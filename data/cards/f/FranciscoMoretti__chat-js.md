# FranciscoMoretti/chat-js

⭐ 1,207 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/FranciscoMoretti/chat-js) · [官网](https://chatjs.dev) · 个人维护

**AI 聊天应用脚手架：生成可自有的聊天代码与 Agent 运行时**

ChatJS 提供 CLI 脚手架（npx chat-js@beta create），生成基于 Next.js/TypeScript/shadcn/ui 的聊天应用，含流式响应、会话保存与 Better Auth 认证；内置 EVE 持久化 Agent 运行时，负责运行对话与工具、保存执行状态、处理审批并支持客户端重连进行中的响应。可选能力包括上传、项目、分享、网页搜索、代码执行、图像生成与 MCP 连接器，工具与插件以可编辑源文件形式安装。要求 Node.js 24+，配置 PostgreSQL，可部署至 Vercel 或自托管，当前处于 1.0 beta，API 与生成代码可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 脚手架生成可编辑、可提交到仓库的完整聊天应用源码
- EVE Agent 运行时持久化执行状态、处理审批、支持重连进行中的响应
- 多模型网关选择：Vercel AI Gateway、OpenRouter、OpenAI、LiteLLM 或 OpenAI 兼容端点
- 通过 npx chat-js@beta add mcp 添加 MCP 连接器

## 适用场景

- 快速生成一个自己掌握源码的 AI 聊天应用
- 搭建需要工具调用与人工审批的 Agent 应用
- 部署到 Vercel 或自托管的对话产品原型

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: ChatJS — The building blocks for your AI app
> L36: - **A working chat app.** Next.js, TypeScript, and shadcn/ui with streaming responses, saved conversations, and Bet
> L37: - **A durable agent runtime.** EVE runs conversations and tools, persists execution state, handles approvals, and l

## 星数曲线

```mermaid
xychart-beta
    title "FranciscoMoretti/chat-js 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1201 --> 1209
    line [1202, 1203, 1204, 1205, 1206, 1208, 1207, 1206, 1205, 1206, 1207, 1207]
```

2026-11-12 1,202 → 2026-12-11 1,207（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cd810c748e28` · [字段定义](../../DATASET.md)*
