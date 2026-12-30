# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 组织维护

**为开发者提供实时检视 AI 编码代理 API 调用的代理与面板**

基于 .NET 的反向代理加 Web 面板，部署在本机（端口 8888 代理、5001 面板），拦截并展示编码代理与 Anthropic Messages API 之间的每个请求与响应，包括头部、请求体、SSE 流事件、token 用量与时延。面板提供 HTTP Inspector、对话视图、Agent Timeline、Context 构成估算、Cost 缓存分析、Anthropic 模型参数总览、Token lab 与 MCP 流量观察等视图。需要 .NET 10 SDK，从源码构建运行；上游可改指向任意 Anthropic 兼容端点（如 LM Studio 本地模型），但不翻译 OpenAI 格式。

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

- 实时捕获并展示请求/响应头部、正文与流式 SSE 事件
- Agent Timeline 以 git 图形式展示主代理与子代理分支
- Context 页估算请求构成（工具、系统提示、CLAUDE.md、历史等）
- MCP Observer 作为代理捕获 Claude Code 与 HTTP MCP 服务器间流量

## 适用场景

- 调试 Claude Code 会话中的 API 请求与工具调用细节
- 分析会话 token 消耗与缓存节省，定位最贵的提示
- 检视子代理编排过程与 MCP 工具调用流量
- 对比模型在不同 effort 级别下的输出表现

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for the Claude API. See every request and response between your coding agent an
> L29: In a second terminal, point Claude Code at the proxy (`source EnableProxy.sh`, or `EnableProxy.bat` / `.\EnableProx
> L130: - **Port 8888** - The reverse proxy (HTTP, point your coding agent here)

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-13", "2026-12-30"]
    y-axis "stars" 54 --> 57
    line [55, 56, 55, 55]
```

2026-12-01 55 → 2026-12-30 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e4da3e5aa215` · [字段定义](../../DATASET.md)*
