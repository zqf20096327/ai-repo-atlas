# tensorpass/aiconnect

⭐ 358 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**让网站 AI 功能运行在访客自有 AI 账号上的 SDK**

TensorPass 的开源 SDK：为网站提供 AI 聊天、可回答的搜索条或 AI 模式，推理请求经 AI Wallet（浏览器扩展或 iOS/Android 应用）以访客自己的 ChatGPT/Claude/Gemini/OpenRouter 账号发出，网站不承担推理费用、无需持有 provider key。站点通过 MCP server 暴露自有数据与工具，访客的模型经 SDK 调用。提供 React、Web Components、WordPress、Shopify 等集成与站点密钥机制。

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

- 推理计费归属访客账号，站点零成本且不持有 provider key
- 站点经 MCP server 暴露数据与工具，模型在页面内调用
- 提供 React Hooks、Web Components、WordPress 插件、Claude Code 插件等多形态集成
- 站点密钥开启免费回答、登录、探索与连接器四项功能

## 适用场景

- 给文档站或电商站加一个由访客账号付费的 AI 聊天
- 实现能查询站内目录、订单或文档的搜索条
- 避免自持 API key 下的按次付费与滥用风险

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L79: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L89: The site keeps its own data and tools. It exposes them as an MCP server, and the visitor's model calls them from th

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1 --> 390
    line [33, 42, 46, 47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358]
```

2026-11-23 33 → 2026-12-22 358（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4fc1e5c1873a` · [字段定义](../../DATASET.md)*
