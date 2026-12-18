# cramt/m365-copilot-proxy

⭐ 225 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有的 M365 Copilot 许可证封装为 OpenAI 兼容后端供编码 agent 使用**

将 Microsoft 365 Copilot 的 SignalR WebSocket 协议翻译为 OpenAI 兼容的 /v1/chat/completions 与 /v1/models 接口，面向 pi、OpenClaw 等 OpenAI 兼容编码 agent。核心机制：通过 Copilot Studio agent 注入服务端系统提示、以 Markdown fence 格式模拟 tool_calls、并借助 shell 路由利用模型自发生成 bash 块的行为实现多轮工具调用；每会话复用同一 M365 会话以节省每会话 600 条的消息配额。限制：仅支持工作/学校 Entra ID 账户，个人账户不可用；登录需 TOTP 种子或一次性交互审批。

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

- 将 M365 Copilot WebSocket/SignalR API 封装为 OpenAI 兼容接口，支持 /v1/chat/completions 与 /v1/models
- 以 Markdown fence + shell 路由模拟 OpenAI tool_calls，无需额外许可证或 MCP
- 经 PowerPlatform API 自动创建 Copilot Studio agent 作为服务端系统提示
- 返回模型思维链为 reasoning_content，支持流式 delta 与 pi/opencode 的思考展示

## 适用场景

- 用已有的 M365 Copilot 企业许可证作为编码 agent 的 LLM 后端
- 让 pi、OpenClaw 等 OpenAI 兼容客户端接入 M365 Copilot
- 企业内 MFA 受限租户下配置无头登录

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L9: M365 Copilot uses a SignalR WebSocket protocol, not the OpenAI API. This project translates between the two:
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 179 --> 229
    line [183, 184, 185, 187, 191, 195, 200, 201, 203, 207, 211, 213, 214, 215, 217, 218, 221, 223, 225]
```

2026-11-19 183 → 2026-12-18 225（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8e10133748fb` · [字段定义](../../DATASET.md)*
