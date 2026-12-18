# flohoeller/affectui

⭐ 1,712 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**面向 AI agent 应用的 React UI 组件库**

affectUI 是一组 React 组件库，覆盖 agent 运行（runs）、工具调用、链路追踪（traces）、任务交接（handoffs）、审批与上下文窗口等 agent 场景组件，同时包含按钮、表单、图表等通用 UI 组件。每个组件为单个 .tsx 文件、样式内置，无需 Tailwind 或 CSS 配置；通过 shadcn CLI 的 registry URL 安装，或经 MCP server 让 Claude Code、Cursor、Codex 等 AI 工具检索并添加组件。要求 React 19，标注 Pro 的组件不在本仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Agent Tree、Tool Call Card、Trace Waterfall、Agent Inbox 等 agent 场景组件，含状态、成本与耗时展示
- 每个组件为单一 .tsx 文件、样式内置，无需 Tailwind/CSS/动画库配置
- 提供 MCP server 与 llms.txt，供 Claude Code、Cursor、Codex、v0 等工具检索和安装组件
- 内置暗色模式、无障碍支持与 prefers-reduced-motion 适配

## 适用场景

- 为 agent 应用搭建任务进度、审批与人工介入界面
- 为 agent 运行做工具调用与成本耗时的可视化展示
- 在已有 React 项目中快速添加带动画的通用 UI 组件

## 场景标签

 · 领域:前端开发/agent UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 798 --> 1795
    line [881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712]
```

2026-11-19 881 → 2026-12-18 1,712（+831）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `005cf749234f` · [字段定义](../../DATASET.md)*
