# tensorpass/aiconnect

⭐ 966 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**网站 AI 功能 SDK：让访客用自己的 AI 账户回答**

TensorPass 的开源 SDK，供网站添加 AI 聊天、可回答的搜索栏或 AI 模式，推理跑在访客自己的 ChatGPT/Claude/Gemini/OpenRouter 等账户上，网站不付费、不持提供商密钥。访客通过 AI Wallet 浏览器扩展或 TensorPass iOS/Android 应用连接账户；网站以 MCP server 暴露自有数据与工具，SDK 在页面与钱包间转发请求与流式回答。含 React、Web Components 包、WordPress/Claude Code 插件及多个示例工程。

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

- 推理费用计入访客自身订阅计划，网站不需提供商密钥
- 网站以 MCP server 暴露数据/工具，模型经页面调用
- 提供 React hooks、Web Components（<aiconnect-chat>/<aiconnect-search>）与 WordPress 插件
- site key 机制启用免费额度、登录、Explore 列举与 connector

## 适用场景

- 给文档站添加基于站点内容的 AI 问答
- 电商目录搜索与预订查询接入访客自有模型
- 为 WordPress/Shopify 站点嵌入 AI 聊天

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L87: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L95: AI Connect is for sites that want a chat, a search bar that answers, or an AI mode, without paying for every answer
> L123: The SDK is four packages under the `@tensorpass` scope, plus a demo, three examples, a WordPress plugin and a Clau

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 1057
    line [47, 49, 50, 52, 54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738, 831, 966]
```

2026-11-28 47 → 2026-12-27 966（+919）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `96390004759a` · [字段定义](../../DATASET.md)*
