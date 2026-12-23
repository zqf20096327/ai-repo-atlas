# cramt/m365-copilot-proxy

⭐ 229 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把 M365 Copilot 转成 OpenAI 兼容 API 的代理，供编程 agent 使用**

将 Microsoft 365 Copilot 的 SignalR WebSocket 协议封装为 OpenAI 兼容接口，提供 /v1/chat/completions、/v1/models、/v1/responses 与 /v1/messages 端点，面向 pi、OpenClaw、Codex、Claude Code 等 OpenAI 兼容客户端。工具调用经 Markdown 围栏格式模拟，并通过 Copilot Studio agent 注入服务端系统提示维持多轮循环；每会话复用 M365 对话以节省每会话 600 条消息配额。要求 Entra ID 工作或学校账户与 M365 Copilot Chat 许可，个人账户不被支持；登录支持 TOTP 自动化或交互式浏览器批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI、Responses 与 Anthropic Messages 三种兼容 API 端点
- 以 Markdown 围栏 + shell 块路由模拟 tool_calls，并经 PowerPlatform API 创建 Copilot Studio agent 承载指令
- 会话复用使 600 条消息限额按对话计
- 返回 reasoning_content 并在工具轮解析流式回答

## 适用场景

- 用已有的 M365 Copilot 许可给 pi/OpenClaw 等编程 agent 当后端
- 给 Codex 或 Claude Code 提供本地代理端点
- 在无额外 LLM API 订阅的环境下跑多轮 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI
> L74: - A **work or school (Entra ID) account** with M365 Copilot Chat. Personal Microsoft

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 181 --> 233
    line [185, 187, 191, 195, 200, 201, 203, 207, 211, 213, 214, 215, 217, 218, 221, 223, 225, 226, 227, 228, 229, 229]
```

2026-11-24 185 → 2026-12-23 229（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `3e1a2724b30d` · [字段定义](../../DATASET.md)*
