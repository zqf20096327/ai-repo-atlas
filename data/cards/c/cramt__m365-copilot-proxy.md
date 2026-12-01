# cramt/m365-copilot-proxy

⭐ 203 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有 M365 Copilot 许可变为 OpenAI 兼容编码代理后端**

该代理将 Microsoft 365 Copilot 的 SignalR WebSocket 协议封装为 OpenAI 兼容的 /v1/chat/completions 接口，供 pi、OpenClaw 等 OpenAI 兼容编码代理调用，无需额外许可或 MCP。由于 M365 Copilot 不原生支持 tool_calls，项目通过 Markdown 围栏格式模拟工具调用、shell 块路由与 Copilot Studio agent 注入服务器端指令来支撑多轮代理循环。需 Node.js 24+、pnpm 10+，且要求带 M365 Copilot Chat 的企业（Entra ID）账户，个人账户不受支持。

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

- 将 M365 Copilot WebSocket/SignalR API 翻译为 OpenAI 兼容接口（/v1/chat/completions、/v1/models）
- 以 Markdown 围栏格式与 shell 块路由模拟 OpenAI 风格 tool_calls
- 通过 PowerPlatform API 自动创建 Copilot Studio agent 注入工具调用指令
- 会话复用使 600 条消息限额按会话计算以节省配额

## 适用场景

- 用已有的 M365 Copilot 许可给 pi/OpenClaw 等编码代理提供 LLM 后端
- 让不支持原生工具调用的模型在编码代理中执行多轮工具循环
- 在代理侧获取并展示模型的 reasoning_content 思考链

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 23 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 150 --> 207
    line [159, 162, 164, 165, 154, 168, 170, 173, 174, 175, 176, 180, 181, 183, 184, 185, 187, 191, 195, 200, 201, 203, 203]
```

2026-10-29 159 → 2026-12-01 203（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b3c64e9e3e3b` · [字段定义](../../DATASET.md)*
