# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**本地优先的可视化 AI agent 工作台：连接模型与工具，编排自动化**

FLUJO 是一个开源、本地优先的 AI 工作空间：用户保存模型与应用（MCP 服务器）连接后，用自然语言步骤列表或可视化节点图构建可复用的 agent，支持分支、循环、子流与多 agent 交接。提供聊天调试（断点、单步执行、工具审批）、定时/事件触发的自动化、多 agent 会议（实验性）与带记忆的 agent。工作区存储在本地，通过 OpenAI 兼容 API 与 MCP 传输对外暴露流程供 Cline、Cursor 等客户端复用。提供桌面安装包与浏览器运行方式，服务器需保持运行。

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

- 图形化 agent 编排：列表/地图双视图、分支、循环、子流与 handoff 工具
- MCP 原生应用连接：GitHub 链接/地址/命令自动识别安装，带工具检查器
- 可视化调试器：断点、单步执行、状态检查与可选工具审批
- 多种触发方式的自动化：定时、文件变化、MCP 事件、网页变化、agent 链

## 适用场景

- 把常用模型和工具组合成可复用的 agent，在聊天、定时任务和外部调用中复用
- 通过 MCP 给 agent 接入文件、浏览器与 API 工具，运行前逐一试用
- 搭建定时/事件驱动的自动化流程，例如配合 WhatsApp MCP 服务器做自动回复
- 用可视化调试器逐步排查 agent 流程中每一步的模型输出与工具调用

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-26"]
    y-axis "stars" 673 --> 680
    line [674, 676, 677, 678, 677, 678, 679, 678, 677, 678]
```

2026-11-27 674 → 2026-12-26 678（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b3b77822cac6` · [字段定义](../../DATASET.md)*
