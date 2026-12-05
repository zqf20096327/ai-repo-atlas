# microsoft/Agents-for-js

⭐ 91 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/Agents-for-js) · 组织维护

**给开发者构建多渠道企业级 Agent 的 JavaScript/TypeScript SDK**

Microsoft 365 Agents SDK 的 NodeJS/TypeScript 实现，提供一组 NPM 包用于创建可在 M365、Teams、Copilot Studio、Webchat 等平台运行的对话式 Agent，并支持与 Facebook Messenger、Slack、Twilio 等第三方渠道集成。包覆盖 Activity 协议类型与校验、Express/Fastify 宿主适配、对话框、Teams 扩展、遥测、Azure Blob/CosmosDB 存储等组件，另提供 Copilot Studio Client 直接访问 Copilot Studio 创建的 Agent。要求 Node.js 22+，支持 CommonJS/ES6/TypeScript，各包提供 NPM nightly 构建（@next 标签）。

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

- 多渠道 Agent 托管：Express/Fastify 宿主适配与 Teams/Slack 渠道扩展
- Azure Blob 与 CosmosDB 存储扩展、遥测与分级 debug 日志体系
- Copilot Studio Client 直接与 Copilot Studio Agent 交互
- 每个 NPM 包提供 @next nightly 构建

## 适用场景

- 为 Teams/M365 构建企业级多渠道对话 Agent
- 将已有 Agent 接入 Slack、Messenger、Twilio 等第三方渠道
- 开发需要身份认证与 SSO 的 Agent 应用
- 从 TypeScript/JavaScript 项目集成 Agent 托管与状态管理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: The Microsoft 365 Agent SDK simplifies building full stack, multichannel, trusted agents for platforms including M36
> L8: The M365 Agent SDK is a comprehensive framework for building enterprise-grade agents, enabling developers to integra
> L18: We offer the following NPM packages to create conversational experiences based on Agents:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agents-for-js 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-14", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 89 --> 93
    line [90, 92, 91, 90, 91, 91]
```

2026-11-01 90 → 2026-12-05 91（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b861ee130b83` · [字段定义](../../DATASET.md)*
