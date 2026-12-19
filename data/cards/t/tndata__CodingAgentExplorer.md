# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 个人维护

**.NET 代理与仪表盘：实时检视 Claude Code 的 API 调用**

基于 .NET 的实时反向代理与 Web 仪表盘，拦截并可视化 Claude Code 与 Anthropic API 之间的请求与响应。提供 HTTP Inspector（完整头部/请求体/SSE 事件/token 用量/时序）、聊天式会话视图与子代理过滤、以 git 图形式展示主代理与子代理关系的 Agent Timeline、MCP 流量观察器，以及 Anthropic 模型参数总览页。上游默认指向 api.anthropic.com，可配置为任何兼容 Anthropic Messages API 的服务器（如 LM Studio 本地端点）。需 .NET 10 SDK，从源码克隆运行；不支持 stdio 传输的本地 MCP 服务器。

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

- 实时拦截并展示完整请求/响应头部、请求体与流式 SSE 事件
- Agent Timeline 以 git 图形式展示主代理与子代理的运行分布
- MCP Observer 充当 HTTP 传输 MCP 服务器的透明代理（端口 9999）
- 上游可配置，支持指向 Anthropic 兼容的本地端点

## 适用场景

- 调试 Claude Code 的 API 请求与 token 消耗
- 可视化一次运行中子代理的并行展开过程
- 检查 Claude Code 与 MCP 服务器之间的工具调用
- 通过兼容端点观察本地模型运行时的请求流量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for inspecting Claude Code API calls. Intercept, visualize, and analyze every r
> L27: In a second terminal, point Claude Code at the proxy (`source EnableProxy.sh`, or `EnableProxy.bat` / `.\EnableProx
> L39: The dashboard offers four views for inspecting your coding agent's activity: HTTP Inspector, Conversation View, Age

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 52 --> 57
    line [53, 54, 55, 56, 55, 55]
```

2026-11-20 53 → 2026-12-19 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `09a2c0079f1e` · [字段定义](../../DATASET.md)*
