# cramt/m365-copilot-proxy

⭐ 236 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**让 OpenAI 兼容编码代理复用现有 M365 Copilot 许可的代理**

将 Microsoft 365 Copilot 的 SignalR WebSocket 协议封装为 OpenAI 兼容接口（/v1/chat/completions、/v1/models、/v1/responses、/v1/messages），供 pi、OpenClaw、Codex、Claude Code 等编码代理作为后端使用。M365 不原生支持 tool_calls，该项目以 Markdown 围栏格式在提示中注入工具定义并解析输出，配合 Copilot Studio agent 与 shell 路由使多轮工具调用可运行。需 Node.js 24+、pnpm、工作/学校 Entra ID 账户与 TOTP 种子或交互式登录；不支持个人 Microsoft 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI、Responses 及 Anthropic Messages 三类兼容端点
- 以 Markdown 围栏格式模拟 tool_calls，经 Copilot Studio agent 与 shell 路由实现多轮工具循环
- 复用同一 M365 会话以节省每会话 600 条消息配额
- 返回模型 reasoning_content，pi 与 opencode 无需配置即显示

## 适用场景

- 用已有的企业 M365 Copilot 许可作为编码代理的 LLM 后端
- 让 OpenClaw、pi、Codex、Claude Code 等代理接入 M365 Copilot
- 无额外 API 预算的团队将代理任务路由到 Copilot 配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 211 --> 237
    line [213, 214, 215, 217, 218, 221, 223, 225, 226, 227, 228, 229, 230, 231, 233, 234, 235, 235]
```

2026-12-04 213 → 2027-01-02 235（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f9c430a338a1` · [字段定义](../../DATASET.md)*
