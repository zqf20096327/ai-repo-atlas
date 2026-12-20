# cramt/m365-copilot-proxy

⭐ 227 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有 M365 Copilot 许可当作 OpenAI 兼容后端供编码 agent 使用**

以 TypeScript 实现的代理：将 M365 Copilot 的 SignalR WebSocket 私有协议翻译为 OpenAI 兼容接口（/v1/chat/completions、/v1/models、Responses、Anthropic Messages），供 pi、OpenClaw、Codex、Claude Code 等编码 agent 调用。工具调用通过 Markdown 围栏格式模拟，并借助 Copilot Studio agent 与 shell 块路由实现多轮循环；复用会话以节省 600 条/会话配额。需企业 Entra 账户与 TOTP 种子或交互式登录，不支持个人账户。从源码经 pnpm 构建安装。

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

- 将 M365 Copilot WebSocket/SignalR API 封装为 OpenAI 兼容接口，另提供 Responses 与 Anthropic Messages 端点
- 通过 Markdown 围栏格式模拟 tool_calls，并注入 Copilot Studio agent 与 shell 块路由实现多轮工具循环
- 会话复用使 600 条消息限制按会话计算以节省配额
- 返回 reasoning_content 思维链，pi 与 opencode 无需配置即可显示

## 适用场景

- 用已有企业 Copilot 许可驱动 pi/OpenClaw 等编码 agent
- 为 OpenAI 兼容客户端提供 M365 Copilot 后端
- 在无额外许可证的条件下获得工具调用能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 180 --> 231
    line [184, 185, 187, 191, 195, 200, 201, 203, 207, 211, 213, 214, 215, 217, 218, 221, 223, 225, 226, 227]
```

2026-11-21 184 → 2026-12-20 227（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d73d7ff76d5d` · [字段定义](../../DATASET.md)*
