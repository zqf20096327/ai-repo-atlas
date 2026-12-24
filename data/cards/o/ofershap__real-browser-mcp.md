# ofershap/real-browser-mcp

⭐ 63 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ofershap/real-browser-mcp) · 个人维护

**让 AI agent 控制你已登录的真实 Chrome 浏览器的 MCP server**

由 Chrome 扩展与本地 MCP server 组成：扩展运行在用户现有 Chrome profile 中，通过 localhost WebSocket 与 server 通信，向 Cursor、Claude Code 等 MCP 客户端暴露 18 个工具（快照、点击、输入、滚动、导航、控制台/网络读取等），使 agent 能在已登录会话和 SSO cookie 环境下操作页面。另提供独立模式，在 Chrome 侧面板中用 Ollama 或 LM Studio 的本地模型驱动浏览器 agent。CI 场景需使用 Playwright。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个浏览器操作工具：快照/截图/点击/输入/滚动/控制台/网络等
- 复用现有 Chrome 会话与 SSO 登录状态，扩展↔server 仅走 localhost WebSocket
- 侧面板本地 agent 支持 Ollama / LM Studio，需支持工具调用的本地模型
- 提供 Agent Plugins 包与 /check-browser 等安装命令教会 agent 使用时机

## 适用场景

- 让 IDE 里的编码 agent 验证我已登录 SSO 的页面上的修复
- 在现有浏览器会话中让 agent 读取控制台、截图或填写表单
- 用本地模型在 Chrome 侧面板中对当前页面做问答和操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Control your existing Chrome tabs with local AI or an MCP agent.
> L55: - **MCP server** - runs on your machine, talks to your AI agent (Cursor, Claude Code, VS Code, …)
> L8:  Connect Cursor, Claude Code or Codex to the same signed-in browser through MCP.

## 星数曲线

```mermaid
xychart-beta
    title "ofershap/real-browser-mcp 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63, 63]
```

2026-11-25 60 → 2026-12-24 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e8c13d78f61e` · [字段定义](../../DATASET.md)*
