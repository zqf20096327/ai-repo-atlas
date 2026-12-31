# tensorpass/aiconnect

⭐ 1,707 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**网站 AI 功能跑在访客自有 AI 账号上的 SDK**

AI Connect 是 TensorPass 的开源 SDK，让网站的 AI 聊天、可回答的搜索框或 AI 模式运行在每位访客自己的 ChatGPT/Claude/Gemini 等账号上，站点不按回答付费、无需持有 provider key。机制：AI Wallet 浏览器扩展或移动应用在页面注入 window.aiwallet，SDK 将对话经钱包用访客凭证发送给 provider 并流式返回；站点数据与工具通过 MCP server 暴露，由访客的模型调用。提供 React、Web Components 包及 WordPress/Claude Code 插件；React 包要求 React 19+。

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

- 访客经 AI Wallet（浏览器扩展/iOS/Android 应用）用自己的账号回答，站点不承担推理费用
- 站点通过 MCP server 暴露自有数据与工具，模型从页面经 SDK 调用
- 提供 React 组件包、无框架的 Web Components（<aiconnect-chat>/<aiconnect-search>）与 jsDelivr 单脚本接入
- 站点密钥（tpk_）经 npx 命令、账号 MCP 服务器或网页三种方式创建

## 适用场景

- 给网站添加不按回答计费的 AI 聊天或可回答的搜索框
- 让访客的模型查询站点自有的目录、预订或文档数据
- WordPress/Shopify 站点以插件或嵌入方式接入站点聊天

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L87: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L127: |`@tensorpass/aiconnect`|`AiConnect`, the connection to the visitor's AI through the wallet. `AiConnect.fetch` and

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1872
    line [52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738, 831, 966, 1136, 1615, 1707]
```

2026-12-02 52 → 2026-12-31 1,707（+1,655）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2a1d8b1b9cb0` · [字段定义](../../DATASET.md)*
