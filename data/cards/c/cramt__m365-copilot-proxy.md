# cramt/m365-copilot-proxy

⭐ 230 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**将企业版 M365 Copilot 包装为 OpenAI 兼容 API 供编码代理使用**

以代理服务器形式将 Microsoft 365 Copilot 的 SignalR WebSocket 协议转换为 OpenAI 兼容接口（/v1/chat/completions、/v1/models、/v1/responses、/v1/messages），供 pi、OpenClaw、Codex、Claude Code 等编码代理作为后端调用。因 M365 不原生支持 tool_calls，采用 Markdown 围栏格式模拟工具调用，并借助自动创建的 Copilot Studio agent 与 shell 路由框架实现多轮代理循环。限制：仅支持工作/学校（Entra ID）账号，登录需 TOTP 种子或一次性交互式批准；基于未公开的 WebSocket API。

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

- 提供 OpenAI、Responses 与 Anthropic Messages 三种兼容端点
- 以 Markdown 围栏格式与 shell 路由模拟 tool_calls
- 通过 PowerPlatform API 自动创建并复用 Copilot Studio agent
- 会话级复用 M365 对话以消耗每会话 600 条消息配额

## 适用场景

- 用已有的 M365 Copilot 许可作为编码代理的模型后端
- 让 OpenClaw/pi 等代理客户端接入企业 Copilot 服务
- 了解 M365 Copilot 未公开 WebSocket API 的协议细节

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L9: M365 Copilot uses a SignalR WebSocket protocol, not the OpenAI API. This project translates between the two:
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 188 --> 233
    line [191, 195, 200, 201, 203, 207, 211, 213, 214, 215, 217, 218, 221, 223, 225, 226, 227, 228, 229, 230, 230]
```

2026-11-26 191 → 2026-12-25 230（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e8d695fedfcd` · [字段定义](../../DATASET.md)*
