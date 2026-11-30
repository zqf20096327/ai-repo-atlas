# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 组织维护

**供开发者实时检查 Claude Code API 调用的代理与仪表板**

用 .NET 实现的反向代理加 Web 仪表板，拦截 Claude Code 与 Anthropic API 之间的全部请求与响应，提供 HTTP Inspector、Conversation View、MCP Observer 三个视图，展示请求头、响应体、SSE 事件、token 用量与首字延迟；另可作为 MCP HTTP 服务的透明代理捕获工具调用，并随附 HookAgent CLI 把 Claude Code hook 事件桥接到仪表板。启动后开放 8888（代理）、9999（MCP 代理）、5000/5001（仪表板）四个端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时捕获并展示请求头、响应体、SSE 流事件与 token 用量
- MCP Observer 以透明代理方式检查 HTTP 传输的 MCP 服务器流量
- HookAgent CLI 将 hook 事件实时桥接到仪表板
- 上游可配置为任何兼容 Anthropic Messages API 的服务器（如 LM Studio 本地模型）

## 适用场景

- 调试时查看 Claude Code 发出的每个 API 请求与响应
- 分析 agent 会话中的 MCP 工具调用内容
- 在技术分享/演示中可视化展示 coding agent 的网络行为

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for inspecting Claude Code API calls. Intercept, visualize, and analyze every r
> L37: The dashboard offers three views for inspecting your coding agent's activity: HTTP Inspector, Conversation View, an
> L84: - **Port 8888** - The reverse proxy (HTTP, point your coding agent here)

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-23", "2026-11-29", "2026-11-30"]
    y-axis "stars" 52 --> 56
    line [53, 54, 55, 55]
```

2026-11-02 53 → 2026-11-30 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2a73ed556254` · [字段定义](../../DATASET.md)*
