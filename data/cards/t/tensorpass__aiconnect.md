# tensorpass/aiconnect

⭐ 831 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 聊天跑在访客自己 AI 账号上的 SDK**

TensorPass 的开源 SDK：站点接入后，AI 聊天/搜索/回答的推理请求由访客自己的 ChatGPT、Claude、Gemini、Grok 或 OpenRouter 账号承担，站点无需持有 provider 密钥、不支付每次回答的费用。请求路径为页面 SDK → AI Wallet（浏览器扩展或 iOS/Android 应用）→ provider，凭据保存在访客钱包内；站点数据与工具以 MCP server 形式暴露，模型经 SDK 调用。提供 React 组件、Web Components、WordPress 插件与 Claude Code 插件，npm 分发，React 19+ 为 React 包的运行要求。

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

- 访客账号承担推理成本，站点无需 provider 密钥
- 凭据保存在 AI Wallet 扩展/应用内，页面经 window.aiwallet 连接
- 站点数据与工具以 MCP server 暴露，模型经 SDK 回环调用
- 提供 React、Vue、Next.js、WordPress、Shopify 等栈的接入方式

## 适用场景

- 给文档站或电商站加一个由访客账号付费的 AI 聊天
- 把站内目录查询、预订查询以 MCP 工具形式交给访客的模型调用
- 避免自己维护 API key 的速率限制与滥用成本

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L87: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L123: The SDK is four packages under the `@tensorpass` scope, plus a demo, three examples, a WordPress plugin and a Clau

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 909
    line [46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738, 831]
```

2026-11-27 46 → 2026-12-26 831（+785）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `41bf129cf88e` · [字段定义](../../DATASET.md)*
