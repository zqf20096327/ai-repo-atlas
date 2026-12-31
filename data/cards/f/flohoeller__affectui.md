# flohoeller/affectui

⭐ 3,125 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**给开发 AI agent 应用的开发者提供 agent 界面 React 组件库**

affectUI 是一组 React 组件库，覆盖 agent 运行、工具调用、trace、handoff、审批等界面元素，同时提供通用 UI 组件（按钮、表单、图表、插画、动效）。每个组件为单个 .tsx 文件、样式内嵌，不依赖 Tailwind 或 CSS 框架；需 React 19，可通过 shadcn CLI 安装，也可让 Claude Code、Cursor、Codex 通过 MCP 服务器自动添加。仓库提供 75 个免费条目，标注 Pro 的条目在仓库外、属 affectUI Pro 付费部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 专用组件：Agent Tree、Tool Call Card、Trace Waterfall、Decision Inbox、Agent Inbox 等
- 每个组件为单文件 .tsx、样式内嵌，无需 Tailwind 或 CSS 配置
- 提供 MCP 服务器与 llms.txt，供 Claude Code/Cursor/Codex/v0 检索并安装组件
- 内置暗色模式、键盘可访问性与 prefers-reduced-motion 支持

## 适用场景

- 为 agent 应用搭建任务进度、审批与工具调用的展示界面
- 在 agent 产品中渲染逐步耗时与成本的 trace 时间线
- 以人工审批（human in the loop）方式审核 agent 提议的操作

## 场景标签

 · 领域:AI 应用开发/前端组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 818 --> 3334
    line [1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032, 2089, 2206, 2321, 2415, 2535, 2786, 3014, 3125]
```

2026-12-02 1,027 → 2026-12-31 3,125（+2,098）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5c0c6b3496a9` · [字段定义](../../DATASET.md)*
