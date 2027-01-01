# tensorpass/aiconnect

⭐ 1,741 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 功能跑在访客自有 AI 账户上的 SDK**

TensorPass 的开源 SDK，供网站接入聊天、可回答的搜索条或 AI 模式，推理计费走访客自己的 ChatGPT/Claude/Gemini/Grok/OpenRouter 账户，站点无需持有 provider key、不按回答付费。访客通过 AI Wallet 浏览器扩展或 TensorPass iOS/Android 应用连接账户；站点数据与工具以 MCP server 暴露，由访客的模型经页面调用。提供 React、Web Components、WordPress、Shopify 等集成包，React 包要求 React 19 及以上。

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

- 访客账户计费模式：站点不付推理费、不持 provider key，凭据留在钱包内
- 站点以 MCP server 暴露自身数据与工具，模型经 SDK 循环调用
- 四个 @tensorpass npm 包：核心客户端、React 组件、Web Components（<aiconnect-chat>/<aiconnect-search>）、CSS 设计令牌
- WordPress 插件与 Claude Code 插件（含 skills 与两个 MCP server）

## 适用场景

- 为网站添加不产生按次推理成本的 AI 聊天
- 在电商或文档站接入能读取站点数据的 AI 搜索
- React/Vue/Svelte/Next.js 项目中以组件形式嵌入 AI 对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L87: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L95: AI Connect is for sites that want a chat, a search bar that answers, or an AI mode, without paying for every answer
> L123: The SDK is four packages under the `@tensorpass` scope, plus a demo, three examples, a WordPress plugin and a Clau

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 1909
    line [54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738, 831, 966, 1136, 1615, 1707, 1741]
```

2026-12-03 54 → 2027-01-01 1,741（+1,687）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b1798a860252` · [字段定义](../../DATASET.md)*
