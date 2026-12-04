# tensorpass/aiconnect

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**网站 AI SDK：让访客用自己的 ChatGPT/Claude/Gemini 账号回答**

TensorPass 的开源 SDK，为网站添加 AI 聊天、可回答的搜索框或 AI 模式，推理运行在访客自己的 AI 账号上。机制：AI Wallet 浏览器扩展在页面注入 window.aiwallet，SDK 将请求经钱包转发到服务商并流式返回；站点通过 MCP server 暴露自有工具供访客的模型调用。站点无需服务商 key、不承担每次回答的费用。提供 npm 安装的核心包、React 组件、Web Components、WordPress 插件与 Claude Code 插件。无扩展的访客可经 OpenRouter 或 TensorPass 计划网页登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 @tensorpass 包：核心 SDK、React 组件、Web Components、设计令牌
- MCP 工具循环：站点工具留在自己服务器，模型由访客账号提供
- 8 KB loader 按需加载约 650 KB 的 Web Components 脚本
- AI Wallet 支持 Chrome/Edge/Brave/Opera 与 Firefox

## 适用场景

- 给网站添加由访客账号付费的 AI 聊天
- 在 WordPress/静态站上一行脚本接入 Web Components 聊天与搜索
- 让访客的模型调用站点的目录搜索/预订查询等 MCP 工具

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L71: |`@tensorpass/aiconnect`|`AiConnect`, the connection to the visitor's AI through the wallet. `AiConnect.fetch` and 

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 21 --> 57
    line [24, 27, 28, 29, 30, 31, 33, 42, 46, 47, 49, 50, 52, 54, 54]
```

2026-11-16 24 → 2026-12-04 54（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fac673b56554` · [字段定义](../../DATASET.md)*
