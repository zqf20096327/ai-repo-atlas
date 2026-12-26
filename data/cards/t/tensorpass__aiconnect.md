# tensorpass/aiconnect

⭐ 831 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**给网站接入访客自有 AI 账号的 SDK，站点免 API key**

TensorPass 开源的 SDK，让网站的 AI 聊天、可回答的搜索栏或 AI 模式运行在每位访客自己的 ChatGPT、Claude、Gemini、Grok 或 OpenRouter 账户上；站点不承担推理费用、不持有 provider key。机制：浏览器扩展或移动端 App（AI Wallet）在页面注入 window.aiwallet，SDK 经 connect() 获批后把对话流式转发到访客凭据所在 provider，工具调用经站点自己的 MCP 服务器完成。提供 React 组件、Web Components、WordPress 插件与 Claude Code 插件。使用前需在 TensorPass 登录生成站点 key。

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

- 访客 BYOK 模式：推理计入访客自己的账户额度，站点无需 provider key
- 站点数据与工具经 MCP 服务器暴露，由访客的模型调用
- 四包组成：核心 SDK、React 组件、Web Components 与设计令牌
- 含 WordPress 插件与 Claude Code 插件

## 适用场景

- 给文档站或商店加一个由访客自己账户付费的聊天
- 做搜索栏或页面级 AI 模式但不想自担 token 成本
- 把站点内容作为 MCP 工具供访客的模型查询

## 场景标签

 · 领域:LLM 基础设施/前端 SDK

## 证据(README 行号)

> L79: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L87: AI Connect is for sites that want a chat, a search bar that answers, or an AI mode, without paying for every answer
> L107: 4. The SDK reads your tool definitions from your MCP server and sends the conversation to the wallet through `chat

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `17df98e16042` · [字段定义](../../DATASET.md)*
