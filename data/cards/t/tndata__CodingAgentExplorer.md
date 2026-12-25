# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 组织维护

**给开发者用的 .NET 代理与面板：实时检视 Claude Code API 调用**

用 .NET 编写的反向代理加 Web 面板，置于 Claude Code 与 Anthropic API 之间，捕获并展示每个请求与响应：完整头、体、流式 SSE 事件、token 用量与首字延迟；提供 HTTP Inspector、会话视图、子代理时间线（git 图式）、MCP 流量观察（端口 9999，仅 HTTP 传输）、Anthropic 模型参数页与 token 实验工具。上游可改指向任何 Anthropic Messages 兼容端点（如 LM Studio 本地模型）。运行需 .NET 10 SDK，从源码 clone 后用 dotnet 运行，通过 source 启用脚本设置 ANTHROPIC_BASE_URL。stdio 传输的 MCP 服务器流量不经过代理。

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

- 实时捕获完整请求/响应头、体与流式 SSE 事件
- Agent Timeline 以 git 图展示主代理与子代理分支
- MCP Observer 拦截 Claude Code 与 HTTP 传输 MCP 服务器之间的流量
- 上游可切换至任何 Anthropic Messages 兼容服务器（如 LM Studio 本地模型）

## 适用场景

- 调试和审查 Claude Code 的每次 API 请求与 token 消耗
- 可视化一次运行中主代理与子代理的调用分布
- 检视 Claude Code 与 MCP 服务器之间的工具调用流量
- 接入 LM Studio 等本地模型并观察 Claude Code 的调用行为

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for inspecting Claude Code API calls. Intercept, visualize, and analyze every r
> L19: You need the .NET 10 SDK. Then:
> L39: The dashboard offers four views for inspecting your coding agent's activity: HTTP Inspector, Conversation View, Age

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-25"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 55, 55]
```

2026-11-26 54 → 2026-12-25 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6f85915b92de` · [字段定义](../../DATASET.md)*
