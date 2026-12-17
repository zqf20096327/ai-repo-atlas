# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**可视构建私有 AI agent 与自动化工作流的本地工作台**

本地优先的开源 AI 工作区：保存模型与应用连接后，以自然语言步骤或图形节点构建可复用 agent，支持分支、循环、子流与模型间交接；通过 Model Context Protocol 接入文件、浏览器、API 等工具，提供执行实时视图、断点调试与工具调用审批。支持定时/webhook/文件变更等自动化触发，并经 OpenAI 兼容 API 与 MCP 传输把流暴露给外部客户端。工作区存储在本机；Windows 提供安装包，Linux/macOS 用 shell 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Easy/Expert 两种模式的图形化 agent 构建器（分支/循环/子流/交接）
- MCP 客户端：工具/资源/提示浏览、调用前检查与本地 MCP 代理复用
- 可视化调试器：断点、单步、状态检查与可选工具审批
- 定时、webhook、文件、工具轮询、网页变更等自动化触发

## 适用场景

- 把多个模型和 MCP 工具编排成一个可复用的 agent
- 对定时报表、文件监控、网页变更等做后台自动化
- 在聊天或调试视图中逐步检查 agent 的工具调用与状态
- 通过 OpenAI 兼容端点把工作流接入 Cline/Cursor 等客户端

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L58: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L97: - **Expert visual mode:** connect Start, AI, connected-app, Static, Subflow and Finish nodes in a graph.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17"]
    y-axis "stars" 673 --> 680
    line [675, 676, 675, 674, 676, 677, 678, 677, 678, 679, 678]
```

2026-11-18 675 → 2026-12-17 678（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ce7c1e7a7887` · [字段定义](../../DATASET.md)*
