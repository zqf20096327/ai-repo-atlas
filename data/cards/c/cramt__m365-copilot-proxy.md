# cramt/m365-copilot-proxy

⭐ 214 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把 M365 Copilot 许可封装为 OpenAI 兼容后端，供编码 agent 使用**

该项目将 Microsoft 365 Copilot 的 SignalR WebSocket 协议封装为 OpenAI 兼容接口（/v1/chat/completions、/v1/models），使已有企业 Copilot 许可的工作/学校账号可作为 pi、OpenClaw 等编码 agent 的 LLM 后端。工具调用通过 Markdown fence 格式模拟（M365 原生不支持 tool_calls），并借助 shell 块路由与 Copilot Studio agent 提升可靠性。限制：仅支持 Entra ID 工作账号，个人账号不可用；需要 TOTP 种子或交互式登录；600 条消息限制按会话计。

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

- 独立 HTTP 代理与 OpenClaw 插件两种部署形态
- Markdown fence 格式模拟 tool_calls，含 shell 块路由机制
- 首次使用自动通过 PowerPlatform API 创建 Copilot Studio agent
- 会话复用与 reasoning_content（思维链）透传

## 适用场景

- 用企业已有的 M365 Copilot 许可驱动编码 agent，不额外付费
- 为 OpenClaw 配置一个 OpenAI 兼容的 provider
- 让不原生支持 tool_calls 的模型在 agent 流程中执行工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI
> L12: 2. **OpenClaw plugin** — Config generator + setup CLI for OpenClaw's provider system.

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 148 --> 220
    line [154, 168, 170, 173, 174, 175, 176, 180, 181, 183, 184, 185, 187, 191, 195, 200, 201, 203, 207, 211, 213, 214, 214]
```

2026-11-06 154 → 2026-12-06 214（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `76f853064d69` · [字段定义](../../DATASET.md)*
