# tensorpass/aiconnect

⭐ 269 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**给网站接入访客自有 AI 账号驱动的聊天/搜索的 SDK**

TensorPass 的开源 SDK：网站通过一个 script 标签或 React/Web Components 组件加入聊天、可回答的搜索条或 AI 模式，推理请求经 AI Wallet 浏览器扩展用访客自己的 ChatGPT、Claude、Gemini、Grok、OpenRouter 账号或 API key 完成，站点不承担 token 费用、不持有 provider key。站点把自己的数据与工具暴露为 MCP server，访客的模型从页面调用。无扩展的访客可用 OpenRouter/TensorPass 网页登录（PKCE）。包含 WordPress 插件与 Claude Code 插件。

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

- 访客自有账号计费：站点零推理成本、不持有 provider key
- 四个 npm 包：核心 SDK、React 组件、Web Components、CSS tokens
- 站点以 MCP server 暴露工具，模型循环调用直至产出答案
- 无扩展访客经 OpenRouter/TensorPass 网页登录（PKCE 回调流程）

## 适用场景

- 给文档站、电商目录站加一个由访客账号付费的 AI 聊天
- 在不引入构建步骤的 WordPress/静态页面加聊天与搜索组件
- 把站内搜索、预订查询作为 MCP 工具暴露给访客的模型

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # AI Connect: the SDK for website AI that runs on your visitors' AI accounts
> L33: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L71: |`@tensorpass/aiconnect`|`AiConnect`, the connection to the visitor's AI through the wallet. `AiConnect.fetch` and 

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 293
    line [24, 27, 28, 29, 30, 31, 33, 42, 46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269]
```

2026-11-17 24 → 2026-12-16 269（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4b32b24405af` · [字段定义](../../DATASET.md)*
