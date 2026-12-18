# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 组织维护

**给开发者实时检查 Claude Code API 调用的 .NET 代理与仪表盘**

以反向代理形式部署在 Claude Code 与 Anthropic API 之间，捕获每个请求与响应，包括流式 SSE 事件、token 用量与时延。仪表盘提供四个视图：HTTP Inspector（请求表格）、Conversation View（按主线程/子代理过滤的聊天式会话流）、Agent Timeline（git 图式的主/子代理时间线）与 MCP Observer（拦截 HTTP 传输的 MCP 服务器流量）。上游地址可配置为任何 Anthropic Messages API 兼容端点（如 LM Studio 本地模型），但 OpenAI 协议服务器不可用；stdio 传输的本地 MCP 服务器流量不经过代理。需 .NET 10 SDK，源码克隆后 dotnet run 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时捕获并展示完整请求/响应头、请求体、SSE 流事件、token 用量与 TTFT
- Agent Timeline 以 git 图形式展示主代理与并行子代理的运行分布
- MCP Observer 透明代理拦截 Claude Code 与 HTTP MCP 服务器间的 JSON-RPC 流量
- 上游可切换为任意 Anthropic Messages API 兼容端点（含 LM Studio 本地模型）

## 适用场景

- 调试 Claude Code 的 API 请求内容、头部与流式事件
- 观察一次运行中主代理与各子代理的调用时序
- 检查 Claude Code 调用 MCP 服务器的工具请求与响应
- 将代理指向本地 Anthropic 兼容端点查看本地模型会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for inspecting Claude Code API calls. Intercept, visualize, and analyze every r
> L38: The dashboard offers four views for inspecting your coding agent's activity: HTTP Inspector, Conversation View, Age
> L94: This starts four endpoints:

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 52 --> 57
    line [53, 54, 55, 56, 55, 55]
```

2026-11-19 53 → 2026-12-18 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3fbdf0824695` · [字段定义](../../DATASET.md)*
