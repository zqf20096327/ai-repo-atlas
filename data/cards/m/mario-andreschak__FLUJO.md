# mario-andreschak/FLUJO

⭐ 677 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**给开发者的可视化多智能体编排工作台：构建、调试并自动化 AI agent**

开源、本地优先的 AI 工作区：保存模型与应用连接后，以自然语言步骤或可视化节点图构建可复用 agent，支持分支、循环、子流与多专家编排。通过 MCP 连接文件、浏览器、API 等工具，提供对话执行视图与可视化调试（断点、单步、工具审批）、定时/文件/网站变更等自动化触发，并提供 OpenAI 兼容 API 与 MCP 传输供外部客户端复用。工作区数据存于本机；Meetings、Personas、Waves 为实验功能。提供桌面安装包、npm、Docker 与源码构建等安装方式。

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

- Agent Builder：普通语言步骤与图节点两种模式，支持分支/循环/子流编排
- MCP 原生接入：curated 应用、Registry、远程 URL、GitHub 仓库或本地命令，含工具检查器
- 自动化触发：cron、webhook、文件变化、工具轮询、网页变化、流完成事件
- OpenAI 兼容端点与 MCP 代理，供 Cline、Roo Code、Cursor 等客户端复用

## 适用场景

- 把模型、工具和子流程组装成可视化多步骤 agent
- 定时或事件驱动的后台自动化（如 WhatsApp 自动回复示例）
- 在 Cursor/Cline 等兼容客户端中调用本地编排好的流程
- 对话调试 agent：断点、单步、检查状态与工具结果

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L60: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L72: Give agents access to files, browsers, APIs and other services through the **Model Context Protocol**.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 673 --> 680
    line [674, 676, 677, 678, 677, 678, 679, 678, 677, 677]
```

2026-11-25 674 → 2026-12-24 677（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1cc5ebc9b49f` · [字段定义](../../DATASET.md)*
