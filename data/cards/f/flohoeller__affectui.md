# flohoeller/affectui

⭐ 1,881 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**面向 AI Agent 界面的 React 组件库（75 个组件）**

affectUI 是一个面向 AI Agent 界面的 React 组件库，覆盖 agent 运行树、工具调用、trace 瀑布图、handoff、审批与上下文窗口等场景，另含输入框、菜单、图表等通用组件。每个组件为单个 .tsx 文件、样式内嵌，不依赖 Tailwind 或动画库；通过 shadcn CLI 安装，或经 MCP 服务器由 Claude Code、Cursor、Codex 添加。要求 React 19，Pro 组件不在本仓库内。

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

- 针对 agent 场景的组件：Agent Tree、Tool Call Card、Trace Waterfall、Decision Inbox、Context Map 等
- 每个组件为单文件 .tsx，样式内嵌，无需 CSS 框架或动画库配置
- 提供 MCP 服务器与 llms.txt，供 Claude Code/Cursor/Codex/v0 搜索并安装组件
- 内置暗色模式、无障碍支持、容器查询响应式与 prefers-reduced-motion

## 适用场景

- 为 agent 应用渲染任务计划、运行进度、审批与 handoff 界面
- 在产品中展示每次 LLM/工具调用的耗时与成本
- 搭建 AI 聊天界面（流式回答、引用、回复操作）
- 让人工在执行前审核 agent 提议的操作

## 场景标签

 · 领域:AI Agent 开发工具/前端组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 811 --> 1978
    line [908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881]
```

2026-11-21 908 → 2026-12-20 1,881（+973）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `54fd4604ba72` · [字段定义](../../DATASET.md)*
