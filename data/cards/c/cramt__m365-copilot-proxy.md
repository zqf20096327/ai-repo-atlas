# cramt/m365-copilot-proxy

⭐ 215 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有的 M365 Copilot 许可证转为 OpenAI 兼容后端供编码 agent 使用**

将 Microsoft 365 Copilot 的 SignalR WebSocket 协议翻译为 OpenAI 兼容接口的代理：提供 /v1/chat/completions 与 /v1/models 端点，并附带 OpenClaw 插件与配置 CLI。由于 M365 不原生支持 tool_calls，项目以 Markdown 围栏格式模拟工具调用，并借助 Copilot Studio agent 与 shell 路由实现多轮循环。要求 Node.js 24+、pnpm 10+ 及持有 M365 Copilot 的企业（Entra ID）账号，登录需 TOTP 种子或交互式批准；个人账号不受支持。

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

- 将 M365 Copilot WebSocket/SignalR 协议封装为 OpenAI 兼容 API（/v1/chat/completions、/v1/models）
- 以 Markdown 围栏格式模拟 tool_calls，经 shell 路由实现多轮 agent 循环
- 首次使用时通过 PowerPlatform API 自动创建带工具指令的 Copilot Studio agent
- 返回 reasoning_content，支持流式 delta 输出，另有 OpenClaw 插件与配置 CLI

## 适用场景

- 用已有的企业 M365 Copilot 许可证为 pi、OpenClaw 等编码 agent 提供模型后端
- 让 OpenAI 兼容客户端接入 M365 Copilot 的对话服务
- 阅读 docs/m365-copilot-api.md 了解 M365 Copilot 未公开的 WebSocket 协议细节

## 场景标签

 · 领域:LLM 基础设施/代理

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI
> L12: 2. **OpenClaw plugin** — Config generator + setup CLI for OpenClaw's provider system.

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 166 --> 219
    line [170, 173, 174, 175, 176, 180, 181, 183, 184, 185, 187, 191, 195, 200, 201, 203, 207, 211, 213, 214, 215, 215]
```

2026-11-10 170 → 2026-12-09 215（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f0e097e0c790` · [字段定义](../../DATASET.md)*
