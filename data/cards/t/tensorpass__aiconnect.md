# tensorpass/aiconnect

⭐ 309 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**网站 AI 功能跑在访客自有 AI 账号上的开源 SDK**

TensorPass 的开源 SDK，让网站添加 AI 聊天、可回答的搜索条或 AI 模式，推理在访客自己的 ChatGPT/Claude/Gemini/Grok/OpenRouter 账号或 API key 上运行，网站无需持有 provider key、不承担每回答的费用。请求经 AI Wallet（浏览器扩展或 iOS 应用）签名转发到 provider 并流式返回；站点数据与工具以 MCP server 暴露，模型从页面调用。提供 React、Web Components、WordPress 插件与 Claude Code 插件四个包。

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

- 一次 script 标签即可添加聊天，支持 React/Vue/Svelte/WordPress/Shopify 快速上手
- 访客凭据留在钱包中，站点不持有 provider key、不计推理成本
- 站点工具通过 MCP server 暴露，模型在页面上执行工具调用循环
- 包含 React 包、Web Components、WordPress 插件与 Claude Code 插件

## 适用场景

- 给网站添加按访客账号计费的 AI 聊天
- 为站点目录或文档提供可回答的搜索条
- 在不引入后端 provider key 的静态站点上接入 AI 功能

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L11: **Add an AI chat to your website that answers on each visitor's own ChatGPT, Claude or Gemini plan. Your site pays 
> L42: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L58: A request from your page goes from the SDK to the wallet, then to the provider, and the answer comes back to your p

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 337
    line [28, 29, 30, 31, 33, 42, 46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309]
```

2026-11-19 28 → 2026-12-18 309（+281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bc2ab80cf84c` · [字段定义](../../DATASET.md)*
