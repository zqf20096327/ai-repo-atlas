# cramt/m365-copilot-proxy

⭐ 231 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有 M365 Copilot 许可转为 OpenAI 兼容后端的代理**

用 SignalR WebSocket 协议连接企业版 M365 Copilot，对外暴露 OpenAI 兼容的 /v1/chat/completions、/v1/responses 与 Anthropic Messages 端点，供 pi、OpenClaw、Codex、Claude Code 等编码 agent 作为模型后端使用。因 Copilot 不原生支持 tool_calls，以 Markdown 围栏格式模拟工具调用，并借助 Copilot Studio agent 与 shell 块路由实现多轮循环；支持会话复用节省每会话 600 条配额。需 Node.js 24+、pnpm、工作/学校 Entra ID 账户及 TOTP 密钥或交互式登录，个人账户不受支持。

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

- OpenAI 兼容 HTTP 代理，附 Responses API 与 Anthropic Messages API 端点
- 通过 Markdown 围栏与 shell 块路由模拟 tool_calls
- 经 PowerPlatform API 自动创建并复用 Copilot Studio agent
- 会话复用使 600 条消息限额按会话计

## 适用场景

- 用已有的 M365 Copilot 企业许可为编码 agent 提供模型后端
- 让 OpenClaw/pi 等支持工具调用的 agent 接入 M365 Copilot
- 为 Codex 或 Claude Code 配置本地代理端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 198 --> 234
    line [201, 203, 207, 211, 213, 214, 215, 217, 218, 221, 223, 225, 226, 227, 228, 229, 230, 231, 231]
```

2026-11-29 201 → 2026-12-28 231（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `cbed94664ed0` · [字段定义](../../DATASET.md)*
