# cramt/m365-copilot-proxy

⭐ 214 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有 M365 Copilot 许可转为 OpenAI 兼容后端的代理**

将 Microsoft 365 Copilot 的 SignalR WebSocket 协议封装为 OpenAI 兼容 HTTP 接口（/v1/chat/completions、/v1/models），供 pi、OpenClaw 等 OpenAI 兼容编码 agent 调用；另提供 OpenClaw 插件与配置 CLI。由于 M365 Copilot 不原生支持 tool_calls，代理通过 Markdown 围栏模板、shell 路由与首次使用时经 PowerPlatform API 创建的 Copilot Studio agent 来模拟工具调用。要求工作/学校 Entra ID 账户与 TOTP 或交互式登录，个人账户不受支持。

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

- 提供 /v1/chat/completions 与 /v1/models 的 OpenAI 兼容 HTTP 代理
- 通过围栏格式、shell 路由与 Copilot Studio agent 模拟 tool_calls
- 支持 reasoning_content 链式思考的流式/非流式透传
- 会话复用以受每会话 600 条消息配额限制

## 适用场景

- 用现有 M365 Copilot 许可作为编码 agent 的模型后端
- 给 OpenClaw 配置企业 Copilot 作为 provider
- 为 OpenAI 兼容客户端提供工具调用能力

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
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 148 --> 220
    line [165, 154, 168, 170, 173, 174, 175, 176, 180, 181, 183, 184, 185, 187, 191, 195, 200, 201, 203, 207, 211, 213, 214]
```

2026-11-02 165 → 2026-12-05 214（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6d8d25da09c4` · [字段定义](../../DATASET.md)*
