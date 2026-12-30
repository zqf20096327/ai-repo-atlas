# tensorpass/aiconnect

⭐ 1,615 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 聊天跑在访客自己的 ChatGPT/Claude/Gemini 账户上的 SDK**

TensorPass 的开源 SDK，为网站添加 AI 聊天、可回答的搜索框或 AI 模式；推理请求由访客通过 AI Wallet 浏览器扩展或 TensorPass iOS/Android 应用，用其自己的 ChatGPT、Claude、Gemini、Grok、OpenRouter 账户或 API key 发出并签名，站点不持 provider key、不承担每次回答的费用。站点通过 site key + 脚本标签或 React/Web Components 组件接入，可暴露 MCP server 供访客的模型调用站点自身数据与工具。提供 React、Next.js、Vue、Svelte、WordPress、Shopify 的快速上手与插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 访客用自己的 AI 账户付费，站点不持有 provider key
- AI Wallet 扩展（Chrome/Firefox）与 TensorPass iOS/Android 应用作为连接层
- 站点数据与工具以 MCP server 暴露，由访客模型经 SDK 调用
- 提供 React 组件、Web Components（<aiconnect-chat>/<aiconnect-search>）及 WordPress/Claude Code 插件

## 适用场景

- 给文档站、电商站添加由访客账户驱动的 AI 问答聊天
- 无需为每个访客 token 付费地提供可回答的搜索框
- 让站点已有的 AI SDK 改为经钱包由访客账户出答案

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: **Add an AI chat to your website that answers on each visitor's own ChatGPT, Claude or Gemini plan. Your site pays 
> L87: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L97: The site keeps its own data and tools. It exposes them as an MCP server, and the visitor's model calls them from th

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 1771
    line [50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738, 831, 966, 1136, 1615]
```

2026-12-01 50 → 2026-12-30 1,615（+1,565）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dd186b0ef189` · [字段定义](../../DATASET.md)*
