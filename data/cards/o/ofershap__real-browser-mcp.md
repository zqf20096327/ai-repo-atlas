# ofershap/real-browser-mcp

⭐ 63 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ofershap/real-browser-mcp) · 个人维护

**让 AI agent 控制你已登录的真实 Chrome 的 MCP 服务器**

由 Chrome 扩展（MV3）与 MCP 服务器两部分组成：扩展运行在用户现有 Chrome profile 中执行工具，服务器通过 localhost WebSocket 与扩展通信，向 Cursor、Claude Code 等任意 MCP 客户端暴露 18 个浏览器工具（快照、截图、点击、输入、导航、控制台、网络请求等）。另含独立侧面板模式，用 Ollama 或 LM Studio 的本地模型驱动浏览器操作，需支持 tool calling 的模型，每步操作需用户批准。不支持 CI 并行干净运行场景。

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

- 18 个浏览器操作工具（快照/截图/点击/输入/导航/调试）
- 复用现有 Chrome profile 的 cookies、会话与 SSO 登录态
- 本地侧面板模式：Ollama 或 LM Studio 驱动，无需 Node.js
- npx --setup 为 Cursor/Claude Code 安装 agent 规则

## 适用场景

- 验证只有已登录会话才能访问的页面修复
- 让 IDE 中的编码 agent 检查浏览器中的实际结果
- 用本地模型在当前标签页上执行页面问答与操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L55: - **MCP server** - runs on your machine, talks to your AI agent (Cursor, Claude Code, VS Code, …)
> L56: - **Chrome extension** - runs inside your real Chrome and executes the tools
> L100: ## Agent Plugins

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d198dc78a71c` · [字段定义](../../DATASET.md)*
