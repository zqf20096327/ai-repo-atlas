# tensorpass/aiconnect

⭐ 309 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 功能运行在访客自己的 ChatGPT/Claude/Gemini 账户上的 SDK**

TensorPass 的开源 SDK，为网站添加 AI 聊天、可回答的搜索框或 AI 模式；推理请求经 AI Wallet（浏览器扩展或 iOS 应用）用访客自己的 AI 账户签名发送，站点不付每条答案费用、不持有 provider key，访客凭据留在钱包内。站点将自己的数据与工具暴露为 MCP server，模型在页面内调用。提供核心包、React 包、Web Components 包与设计包，附 WordPress 插件、Claude Code 插件、demo 与示例；支持 React 19+、Vue、Svelte、WordPress、Shopify 快速上手。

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

- 访客账户付费模式：站点零推理成本、无需 provider key
- 站点工具经 MCP server 暴露，模型从页面内调用
- 四个 npm 包：核心、React、Web Components、设计令牌
- 无扩展浏览器可经 OpenRouter 或 TensorPass 计划登录使用

## 适用场景

- 给文档站或电商页加一个基于访客自己账户的 AI 聊天
- 把目录搜索、预订查询做成 MCP 工具供访客模型调用
- WordPress/Shopify 站点通过插件或 Web Components 接入

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Add an AI chat to your website that answers on each visitor's own ChatGPT, Claude or Gemini plan. Your site pays 
> L40: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L76: The SDK is four packages under the `@tensorpass` scope, plus a demo, an example, a WordPress plugin and a Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 307
    line [27, 28, 29, 30, 31, 33, 42, 46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282]
```

2026-11-18 27 → 2026-12-17 282（+255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7f02965a06c2` · [字段定义](../../DATASET.md)*
