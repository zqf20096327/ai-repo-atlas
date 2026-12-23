# mario-andreschak/FLUJO

⭐ 677 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**可视化构建私有 AI Agent 与自动化流程的本地工作台**

FLUJO 是开源、本地优先的 AI 工作区：一次保存模型与应用连接，用自然语言步骤或图节点构建可复用 Agent，支持分支、循环、子流与多 Agent 交接。通过 MCP（Model Context Protocol）接入文件、浏览器、API 等工具，内置可视化调试器、断点与工具审批。同一套 Agent 可在聊天、定时/事件自动化和外部软件中复用，并提供 OpenAI 兼容 API 与 MCP 传输供其他客户端调用。工作区存储在本机；云端模型请求仍会发送至相应服务商。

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

- 图形化 Agent Builder：Easy 模式逐步描述，Expert 模式连接 Start/AI/应用/子流/Finish 节点
- MCP-native 工具接入：MCP Registry、远程 URL、GitHub 仓库或本地命令，带工具检查器
- 可视化调试：断点、逐节点步进、执行前后的状态检查，可选工具调用审批
- 自动化触发器：定时 cron、Webhook、文件变更、工具轮询、网页变更、流程完成事件

## 适用场景

- 不写代码、用图形界面搭建自己的多 Agent 工作流
- 把保存的 Agent 通过 OpenAI 兼容 API 接入 Cline、Cursor 等外部工具
- 定时任务自动化，如每日报告生成、文件夹文件出现时自动处理
- 通过 WhatsApp MCP 服务器搭建自动回复流程

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L60: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L99: - **Expert visual mode:** connect Start, AI, connected-app, Static, Subflow and Finish nodes in a graph.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 673 --> 680
    line [674, 676, 677, 678, 677, 678, 679, 678, 677, 677]
```

2026-11-24 674 → 2026-12-23 677（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `aa08e3b3a576` · [字段定义](../../DATASET.md)*
