# tndata/CodingAgentExplorer

⭐ 55 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/tndata/CodingAgentExplorer) · [官网](https://nestenius.se/ai/introducing-the-coding-agent-explorer-net/) · 个人维护

**查看 Claude Code 与 API 间请求的 .NET 代理仪表盘**

以 .NET 编写的实时反向代理与 Web 仪表盘，拦截并展示编码 agent 与 Claude API 之间的全部请求/响应：HTTP Inspector 查看头、体与 SSE 事件，会话渲染为聊天流并按主 agent/子 agent 过滤，Agent Timeline 以类 git 图展示运行分布，另有 Context、Cost、Models、Token lab 与 MCP Observer 页面。围绕 Claude Code CLI 构建，也支持 Claude Desktop 与 VS2026 Copilot Chat。需 .NET 10 SDK，从源码构建运行；上游可改为任意 Anthropic Messages API 兼容服务（如 LM Studio），OpenAI-only 服务器不可用。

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

- 实时捕获全部 API 请求/响应头、体与流式 SSE 事件
- Agent Timeline 以 git 图展示主 agent 与子 agent 运行分布
- Context/Cost 页拆解请求构成、token 去向与缓存节省
- MCP Observer 作为代理捕获 Claude Code 与 HTTP MCP 服务器的工具调用

## 适用场景

- 调试 Claude Code 的 API 流量与子 agent 行为
- 分析会话 token 花费与缓存命中情况
- 检查 MCP 工具调用流量
- 对比不同 effort 级别的模型输出

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A real-time .NET proxy and dashboard for the Claude API. See every request and response between your coding agent an
> L29: In a second terminal, point Claude Code at the proxy (`source EnableProxy.sh`, or `EnableProxy.bat` / `.\EnableProx
> L42: The dashboard offers several views for inspecting your coding agent's activity: HTTP Inspector, Conversation View, 

## 星数曲线

```mermaid
xychart-beta
    title "tndata/CodingAgentExplorer 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2027-01-02"]
    y-axis "stars" 54 --> 57
    line [55, 56, 55, 55]
```

2026-12-04 55 → 2027-01-02 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a963a3db463c` · [字段定义](../../DATASET.md)*
