# tensorpass/aiconnect

⭐ 738 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 功能运行在访客自有 AI 账号上的 SDK**

AI Connect 是 TensorPass 的开源 SDK：网站嵌入 AI 聊天/问答搜索后，回答由访客通过 AI Wallet 浏览器扩展或 TensorPass 移动应用，调用其自有的 ChatGPT/Claude/Gemini/Grok/OpenRouter 账号或 API key 生成，站点不承担推理费用、不持服务商密钥。站点可将自身数据与工具暴露为 MCP 服务器，供访客模型在页面内调用。提供 React、Web Components、WordPress、Shopify 等接入方式，React 包需 React 19+。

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

- 回答计费走访客自有账号，站点不持服务商密钥
- 站点数据与工具经 MCP 服务器暴露给访客模型调用
- 提供 React hooks、Web Components（<aiconnect-chat>/<aiconnect-search>）与 WordPress/Shopify 集成
- npm 包含核心 SDK、React 组件、Web Components 与设计 token 四个包

## 适用场景

- 给网站添加不产生按次推理费用的 AI 聊天
- 做能回答问题的搜索栏或站点 AI 模式
- 让访客模型读取站点目录、预订或文档数据

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L1: # AI Connect: the SDK for website AI that runs on your visitors' AI accounts
> L79: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L87: AI Connect is for sites that want a chat, a search bar that answers, or an AI mode, without paying for every answer

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 807
    line [46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738]
```

2026-11-26 46 → 2026-12-25 738（+692）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `44a4c9b8f890` · [字段定义](../../DATASET.md)*
