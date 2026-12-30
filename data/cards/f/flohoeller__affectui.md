# flohoeller/affectui

⭐ 3,014 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**面向 AI agent 界面的 React 组件库**

一组 React 组件，用于渲染 agent 运行相关的界面元素：agent 树、工具调用卡片、追踪瀑布图、handoff、审批收件箱、上下文窗口图，以及聊天、表单等常规 UI。每个组件为单个 .tsx 文件、样式内联，不依赖 Tailwind 或动画库，通过 shadcn CLI 安装或经 MCP server 由 Claude Code、Cursor 等工具添加，源码归用户所有。标注 Pro 的组件不在本仓库内；仓库其余 75 项以 MIT 许可提供。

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

- 每个组件为单个 .tsx 文件，样式内联，无需 CSS 框架或动画库
- 提供 MCP server 与 llms.txt，供编码助手搜索并添加组件
- 组件涵盖 agent 树、工具调用、带每步成本的 trace 时间线、审批与 handoff
- 内置暗色模式、prefers-reduced-motion 支持与容器查询响应式

## 适用场景

- 为 agent 应用搭建运行状态、任务进度与审批界面
- 展示 agent run 的工具调用、耗时与每步成本
- 以 human-in-the-loop 方式在执行前审查 agent 提议的操作

## 场景标签

 · 领域:前端/UI 组件库

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 800 --> 3215
    line [1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032, 2089, 2206, 2321, 2415, 2535, 2786, 3014]
```

2026-12-01 1,001 → 2026-12-30 3,014（+2,013）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cdf0880b2a5d` · [字段定义](../../DATASET.md)*
