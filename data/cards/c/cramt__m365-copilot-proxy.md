# cramt/m365-copilot-proxy

⭐ 234 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把 M365 Copilot 企划许可证转成 OpenAI 兼容后端的代理**

将 Microsoft 365 Copilot 的 SignalR WebSocket 协议封装为 OpenAI 兼容接口（/v1/chat/completions、/v1/responses、/v1/messages），供 pi、OpenClaw、Codex、Claude Code 等编码 agent 复用已有的企业 Copilot 许可。由于 M365 模型不支持原生 tool_calls，通过 Markdown fence 格式模拟工具调用，并借助 Copilot Studio agent 与 shell-routing 机制使多轮 agent 循环可行。需要 Node.js 24+ 与工作/学校 Entra ID 账户；仅支持企业账户，个人 Microsoft 账户不可用；登录需 TOTP 种子或交互式批准。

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

- 将 M365 Copilot WebSocket/SignalR API 转为 OpenAI/Anthropic 兼容接口
- Markdown fence 模拟 tool_calls，shell-routing 将 bash 块路由到 shell 工具
- 首次使用时通过 PowerPlatform API 自动创建带工具指令的 Copilot Studio agent
- 会话复用同一 M365 conversation 以节省配额，600 条限制按会话计

## 适用场景

- 用已有的 M365 Copilot 许可作为编码 agent 的 LLM 后端
- 让 OpenClaw/pi/Codex/Claude Code 等客户端接入企业 Copilot 服务
- 在需要 tool calling 的多轮 agent 任务中复用 M365 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L9: M365 Copilot uses a SignalR WebSocket protocol, not the OpenAI API. This project translates between the two:
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 205 --> 236
    line [207, 211, 213, 214, 215, 217, 218, 221, 223, 225, 226, 227, 228, 229, 230, 231, 233, 234]
```

2026-12-02 207 → 2026-12-31 234（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1c3ab81182cb` · [字段定义](../../DATASET.md)*
