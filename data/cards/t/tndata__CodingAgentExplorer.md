# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 组织维护

**给 Claude Code 用户的 API 调用实时代理与检查仪表盘**

用 .NET 实现的反向代理与 Web 仪表盘：将 Claude Code 的流量经本地 8888 端口转发到 Anthropic API，实时捕获请求/响应头、正文、SSE 流事件、token 用量与首 token 延迟，并提供三个视图——HTTP Inspector、聊天式 Conversation View 与拦截 HTTP 型 MCP 服务器流量的 MCP Observer（9999 端口）。附带 HookAgent CLI 桥接 Claude Code hook 事件到仪表盘。上游可在设置页、环境变量或 appsettings.json 中改为任何 Anthropic Messages API 兼容端点（如 LM Studio 本地模型），不翻译请求格式。仅支持 HTTP 传输的 MCP 服务器，stdio 类需经 HookAgent。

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

- 实时捕获并展示 Claude Code 与 Anthropic API 之间的全部请求/响应与 SSE 流事件
- MCP Observer 以透明代理拦截 Claude Code 与 HTTP 型 MCP 服务器的 JSON-RPC 流量
- HookAgent CLI 桥接 hook 事件（会话起止、工具调用、权限请求）到仪表盘
- 上游可切换到任何 Anthropic Messages API 兼容服务器（如 LM Studio 本地模型）

## 适用场景

- 调试时查看 Claude Code 实际发送的 API 请求与流式响应细节
- 检查 Claude Code 调用 MCP 工具的具体请求与返回内容
- 观察 token 用量、模型选择与响应时延
- 将代理指向本地模型端点观察 Claude Code 与本地模型的交互

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for inspecting Claude Code API calls. Intercept, visualize, and analyze every r
> L84: - **Port 8888** - The reverse proxy (HTTP, point your coding agent here)
> L147: By default the proxy on port 8888 forwards to `https://api.anthropic.com`. You can point it at any other server th

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 52 --> 57
    line [53, 54, 55, 56, 55, 55]
```

2026-11-18 53 → 2026-12-17 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1283d4e9ccae` · [字段定义](../../DATASET.md)*
