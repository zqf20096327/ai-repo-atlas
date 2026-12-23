# cramt/m365-copilot-proxy

⭐ 229 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有 M365 Copilot 许可封装为 OpenAI 兼容后端供编码 agent 使用**

一个 TypeScript 代理，将 Microsoft 365 Copilot 的 SignalR WebSocket 协议转译为 OpenAI 兼容接口，提供 /v1/chat/completions、/v1/models、/v1/responses 与 /v1/messages 端点，供 pi、OpenClaw、Codex、Claude Code 等 OpenAI 兼容客户端调用。由于 M365 Copilot 不原生支持 tool_calls，项目通过 Markdown fence 格式与 shell-routing 提示注入模拟工具调用，并在首次使用时经 PowerPlatform API 创建带工具指令的 Copilot Studio agent。每个会话复用同一 M365 对话以节省 600 条/会话配额。要求工作/学校 Entra ID 账户，个人 Microsoft 账户不支持；认证支持 TOTP 种子自动化登录或交互式浏览器审批，部分租户需客户端证书。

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

- 提供 /v1/chat/completions、/v1/responses 与 /v1/messages 三种兼容端点
- 通过 Markdown fence 与 shell-routing 框架模拟 tool_calls
- 经 BAP 与 Copilot Studio API 自动创建带服务端系统提示的 agent
- 会话级对话复用以节省 600 条/会话的消息配额

## 适用场景

- 让 pi/OpenClaw 等编码 agent 使用已有的 M365 Copilot 企业许可作为后端
- 为 Codex 或 Claude Code 接入 M365 Copilot 聊天服务
- 在企业 Entra ID 环境下自动化 M365 Copilot 登录（TOTP 或交互式审批）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d3efecc3b741` · [字段定义](../../DATASET.md)*
