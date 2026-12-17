# microsoft/Agents-for-js

⭐ 91 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/Agents-for-js) · 组织维护

**M365 Agent SDK for JavaScript：为开发者构建多渠道企业级 Agent**

Microsoft 365 Agent SDK 的 JavaScript/TypeScript 实现，提供一系列 NPM 包用于构建可在 M365、Teams、Copilot Studio、Webchat 等平台运行的多渠道 Agent，并集成 Facebook Messenger、Slack、Twilio 等第三方渠道。SDK 提供 Agent 托管（express/fastify）、Activity 协议类型与校验、对话框、遥测、Azure Blob/CosmosDB 存储、Teams 扩展及 Copilot Studio 客户端等组件，可整合 Azure AI Foundry SDK 与 Semantic Kernel。要求 Node.js 22+，支持 CommonJS/ES6/TypeScript，各包提供 @next 每夜构建与 debug 日志体系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12+ 个 NPM 包：托管、对话框、遥测、存储扩展、Teams/Slack 渠道扩展
- Copilot Studio Client 支持直接与 Copilot Studio 创建的 Agent 交互
- 按子系统划分的 debug 日志过滤器（auth/adapter/state/streaming/agent-to-agent）
- 支持 CommonJS、ES6 与 TypeScript，含 sourcemap 调试

## 适用场景

- 在 Teams/M365/Webchat 等多渠道部署企业对话 Agent
- 为 Copilot Studio 中的 Agent 构建直连客户端
- 将 Agent 接入 Slack、Facebook Messenger、Twilio 渠道
- 基于 express/fastify 托管并编排多 Agent 协作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: The Microsoft 365 Agent SDK simplifies building full stack, multichannel, trusted agents for platforms including M36
> L8: The M365 Agent SDK is a comprehensive framework for building enterprise-grade agents, enabling developers to integra
> L18: We offer the following NPM packages to create conversational experiences based on Agents:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agents-for-js 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-02", "2026-12-17"]
    y-axis "stars" 89 --> 92
    line [91, 90, 91, 91]
```

2026-11-18 91 → 2026-12-17 91（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bba8df28675f` · [字段定义](../../DATASET.md)*
