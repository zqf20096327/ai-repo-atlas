# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**本地优先的可视化多 Agent 构建与自动化工作台**

FLUJO 是开源的本地优先 AI 工作区：保存模型与应用连接后，以自然语言步骤或图结构节点（Start/AI/连接应用/Subflow/Finish）构建可复用 Agent，支持分支、循环、子流程与多专家协调。内置可视化调试器（断点、单步、状态检查）、工具调用审批、定时/网页钩子/文件监控等自动化触发，并通过 OpenAI 兼容 API 与 MCP 传输对外暴露流程供 Cline、Cursor 等客户端调用。工作区数据存储在本机；Meetings、Personas、Waves 为实验性功能。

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

- 图形化 Agent 构建器：分支、循环、子流程与 handoff 编排
- MCP 连接管理：工具/资源/提示浏览、调用前检查器、本地 MCP 代理
- 可视化调试器与可选工具审批
- 定时、Webhook、文件、工具轮询、页面变更等多种自动化触发

## 适用场景

- 可视化搭建并调试多步骤 Agent 工作流
- 把保存的流程定时或按事件自动运行
- 通过 OpenAI 兼容 API 或 MCP 让外部客户端复用自有流程
- 经 Ollama 使用本地模型构建私有 Agent

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L58: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L202: Reuse FLUJO from Cline, Roo Code, Cursor, an OpenAI SDK client or another compatible MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-05"]
    y-axis "stars" 664 --> 679
    line [670, 665, 673, 675, 676, 675, 674, 676, 677, 678]
```

2026-11-02 670 → 2026-12-05 678（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf7f171b608c` · [字段定义](../../DATASET.md)*
