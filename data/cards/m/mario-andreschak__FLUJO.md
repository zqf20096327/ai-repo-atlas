# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**可视化构建本地优先多 Agent 工作流的 MCP 编排工作台**

本地优先的开源 AI 工作区：一次保存模型与应用连接，用自然语言步骤或可视化图节点（分支、循环、子流程、handoff）构建可复用 Agent；通过 MCP 连接文件、浏览器、API 等工具，支持断点调试、工具调用审批，并可按计划、Webhook、文件变化等触发器自动化运行。工作区存储在本机，云端模型只接收发送的请求。提供桌面安装包、npm/npx、Docker 与源码构建方式；外部可经 OpenAI 兼容 API、MCP transport 与本地 MCP 代理复用配置。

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

- 图式 Agent Builder：Easy 自然语言步骤与 Expert 可视化节点两种视图
- MCP 原生连接：curated apps、MCP Registry、远程 URL、GitHub 仓库、本地命令
- 可视化调试器：断点、单步执行、状态检查、上下文窗口计量
- 多触发器自动化：计划、Webhook、文件变化、工具轮询、页面变化、流程事件

## 适用场景

- 零代码搭建连接自有模型与工具的私人 Agent
- 将保存的流程接入计划任务或 Webhook 实现自动化
- 通过 OpenAI 兼容 API 或 MCP 把流程暴露给 Cline、Cursor 等客户端

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L60: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L99: - **Expert visual mode:** connect Start, AI, connected-app, Static, Subflow and Finish nodes in a graph.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 673 --> 680
    line [675, 674, 676, 677, 678, 677, 678, 679, 678, 678]
```

2026-11-22 675 → 2026-12-21 678（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d4318b6797b4` · [字段定义](../../DATASET.md)*
