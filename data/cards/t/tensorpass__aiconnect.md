# tensorpass/aiconnect

⭐ 341 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 聊天运行在访客自有 AI 账号上的 SDK**

TensorPass 的开源 SDK，为网站添加 AI 聊天、可回答的搜索框或 AI 模式，推理请求经 AI Wallet（浏览器扩展或 iOS/Android 应用）以访客自己的 ChatGPT、Claude、Gemini、Grok 或 OpenRouter 账号执行，站点无需持有供应商密钥、不承担每次回答的费用。站点将自身数据与工具暴露为 MCP 服务器，由访客的模型经 SDK 调用。提供四个 @tensorpass 包：核心客户端、React 组件、Web Components 与设计令牌，另附 WordPress 插件、Claude Code 插件、demo 与示例。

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

- 一行 script 标签加一个元素即可在任意页面加入聊天（jsDelivr 分发）
- 访客凭据保存在 AI Wallet 中，站点不持供应商密钥、不为回答付费
- 站点以 MCP 服务器暴露自有数据与工具，模型由访客账号提供
- 提供 React hooks、Web Components、WordPress 插件与 Claude Code 插件四种接入形态

## 适用场景

- 为网站文档、目录或预订查询添加由访客账号付费的 AI 聊天
- 把站内搜索升级为能回答问题的搜索框
- 让访客用自己的 ChatGPT/Claude/Gemini 额度使用站点的 AI 功能

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L42: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L82: |`@tensorpass/aiconnect`|`AiConnect`, the connection to the visitor's AI through the wallet. `AiConnect.fetch` and 

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 372
    line [31, 33, 42, 46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341]
```

2026-11-22 31 → 2026-12-21 341（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71eda5ade7ad` · [字段定义](../../DATASET.md)*
