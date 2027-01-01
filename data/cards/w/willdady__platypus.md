# willdady/platypus

⭐ 138 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/willdady/platypus) · [官网](https://platypus.chat) · 组织维护

**自托管多租户 AI Agent 平台：团队在自己的基础设施上常驻运行代理**

开源全栈应用，用于构建具备推理、工具调用与触发器机制的 AI Agent：代理可被 cron、工作区事件或 HTTP 调用触发，在服务端持续运行；内置看板、沙箱、MCP 连接、记忆、制品与通知等工具集，按组织/工作区做多租户隔离。用户自带模型（托管、代理或本地），经 Vercel AI SDK 支持多家云端与本地运行时。Docker Compose 一键安装，支持 Linux/macOS（Windows 经 WSL），MIT 许可，登录为邮箱密码、无 SSO。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理常驻服务端，由 cron、工作区事件或 HTTP 触发运行
- MCP 与 A2A 协议：连接本地/远程数据源并向外部代理开放端点
- 按工作区隔离的沙箱（Docker/SSH 可插拔后端）与共享记忆
- 插件 SDK 可扩展工具集、沙箱后端与网页搜索后端

## 适用场景

- 在内部基础设施上为团队部署常驻 AI 代理
- 让代理自动管理看板任务并推送通知与 webhook
- 通过 MCP 让代理安全接入企业内部数据源

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Platypus is an open-source, full-stack application for building AI Agents that reason, use tools, and keep working 
> L44: - **🌐 Provider Agnostic:** Powered by the Vercel AI SDK — OpenAI, Anthropic, Google, Bedrock, and OpenRouter, plus 
> L56: Needs Linux or macOS (Windows via WSL) and Docker with Compose v2. The installer pins the latest release, generates

## 星数曲线

```mermaid
xychart-beta
    title "willdady/platypus 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 132 --> 139
    line [133, 134, 135, 136, 137, 138, 138]
```

2026-12-03 133 → 2027-01-01 138（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b059b2637845` · [字段定义](../../DATASET.md)*
