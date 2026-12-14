# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**本地优先的可视化 AI 代理构建与自动化工作台**

FLUJO 是一个开源、本地优先的 AI 工作区：保存模型与应用连接后，以自然语言步骤或可视化图形构建可复用代理，支持分支、循环、子流程与多代理编排。通过 MCP 协议接入文件、浏览器等工具，提供执行调试器、定时/ Webhook/文件变更等自动化触发、多代理会议与 Persona 实验功能，并可经 OpenAI 兼容 API 或 MCP 端点供外部客户端复用。需本地服务器持续运行。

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

- 可视化/自然语言两种方式构建代理，支持分支、循环、子流程与移交编排
- MCP 原生连接： curated 应用、MCP Registry、GitHub 仓库或本地命令接入工具
- 自动化触发：定时、Webhook、文件变更、工具轮询、网页变化与流程事件
- OpenAI 兼容 API 与 MCP 传输端点，可从外部客户端复用流程

## 适用场景

- 将多个模型与工具串联成带分支的多步骤代理工作流
- 定时或事件触发运行报告生成、文件处理等后台自动化
- 调试时单步执行节点、断点检查状态与工具调用审批
- 把已构建的代理流程作为 API 或 MCP 工具供其他软件调用

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L58: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L97: - **Expert visual mode:** connect Start, AI, connected-app, Static, Subflow and Finish nodes in a graph.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-15", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-14"]
    y-axis "stars" 673 --> 679
    line [675, 676, 675, 674, 676, 677, 678, 677, 678, 678]
```

2026-11-15 675 → 2026-12-14 678（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `63603c76cb50` · [字段定义](../../DATASET.md)*
