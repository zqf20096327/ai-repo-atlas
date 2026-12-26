# flohoeller/affectui

⭐ 2,415 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**面向开发者的 AI Agent 界面 React 组件库**

面向 AI Agent 产品前端开发的 React 组件库：提供 Agent 运行树、工具调用卡片、Trace 时间线、任务交接、审批收件箱、上下文窗口可视化等 Agent 专用组件，并附带按钮、表单、图表等通用 UI 组件。每个组件为单个 .tsx 文件、样式内嵌，无需 Tailwind 或 CSS 配置；React 19、Next.js/Vite/Remix 环境即可使用，支持深色模式、无障碍与响应式。通过 shadcn CLI 注册表安装，或经 MCP 服务器由 Claude Code、Cursor 等编码助手检索添加。Pro 组件不在本仓库内。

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

- Agent 专用组件：运行树、工具调用卡片、Trace 瀑布、handoff、审批收件箱
- 每个组件为单个 .tsx 文件，样式内嵌，无需 Tailwind/CSS 配置
- 提供 MCP 服务器与 llms.txt，供编码助手检索并添加组件
- 支持深色模式、prefers-reduced-motion、容器查询响应式

## 适用场景

- 为 Agent 产品搭建运行进度、审批与决策的界面
- 在应用中展示工具调用与各步骤耗时成本
- 用编码助手通过 MCP 按需添加 UI 组件

## 场景标签

 · 领域:前端开发/Agent UI 组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 839 --> 2558
    line [982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032, 2089, 2206, 2321, 2415]
```

2026-11-27 982 → 2026-12-26 2,415（+1,433）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ec3db5f3c9fe` · [字段定义](../../DATASET.md)*
