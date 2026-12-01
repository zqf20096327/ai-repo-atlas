# flohoeller/affectui

⭐ 1,001 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**面向 AI Agent 界面的 React 组件库，每个组件单文件**

affectUI 提供用于渲染 Agent 行为的 React 组件：Agent 树、工具调用卡片、Trace 瀑布图、Handoff、审批收件箱、上下文窗口可视化，以及聊天输入、流式回答、引用等通用 UI；另有按钮、表单、菜单等常规组件。每个组件为单个 .tsx 文件、样式内联，不依赖 Tailwind 或动画库；需 React 19，通过 shadcn CLI 从 registry 安装，或由 Claude Code、Cursor、Codex 经 MCP 服务器添加；部分条目标注 Pro，不在本仓库内。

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

- 组件覆盖 Agent 运行状态：runs、tool calls、traces、handoffs、approvals、context window
- 每个组件为单个 .tsx 文件、样式内联，无需 Tailwind 或 CSS 配置
- 提供 MCP 服务器与 llms.txt，供 Claude Code、Cursor、Codex、v0 查找并安装组件
- 内建暗色模式、键盘支持、container queries 与 prefers-reduced-motion 支持

## 适用场景

- 为 Agent 应用构建运行进度、任务计划与审批界面
- 展示 Agent 的工具调用过程、耗时与每步成本
- 实现人在环中的动作审核界面
- 为通过 MCP 接入的工具构建展示界面

## 场景标签

 · 领域:AI 应用开发/前端组件库

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 160 --> 1077
    line [365, 381, 397, 410, 416, 236, 546, 687, 732, 755, 783, 806, 827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1001]
```

2026-10-29 365 → 2026-12-01 1,001（+636）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2d0e7c24f809` · [字段定义](../../DATASET.md)*
