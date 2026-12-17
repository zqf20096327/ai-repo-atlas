# flohoeller/affectui

⭐ 1,712 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 个人维护

**为 AI agent 应用提供 React 组件库：渲染运行、工具调用与审批界面**

affectUI 是一个面向 AI agent 应用的 React 组件库，覆盖运行状态、工具调用、trace 时间线、agent 间 handoff、审批与上下文窗口等界面，另含输入框、菜单、图表等通用 UI 组件。每个组件为单一 .tsx 文件且样式内嵌，不依赖 Tailwind 或动画库；通过 shadcn CLI 安装，或经 MCP server 由 Claude Code、Cursor、Codex 等助手添加。组件作为源码归使用者所有。要求 React 19。标注 Pro 的条目属 affectUI Pro，不在本仓库免费列表内。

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

- agent 专用组件：agent 树、工具调用卡片、trace 瀑布图、handoff、审批收件箱
- 每个组件为单一 .tsx 文件，样式内嵌，无 Tailwind/CSS 配置
- 提供 MCP server 与 llms.txt 供编码助手搜索并安装组件
- 组件含暗色模式、无障碍支持与容器查询响应式

## 适用场景

- 为 agent 编排产品构建运行进度与子 agent 树界面
- 实现人工审批 human-in-the-loop 的操作确认界面
- 展示 agent 运行的每步耗时与成本 trace
- 为通用应用快速添加单文件 React UI 组件

## 场景标签

 · 领域:AI 应用前端/开发工具

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 792 --> 1670
    line [865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597]
```

2026-11-18 865 → 2026-12-17 1,597（+732）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5bc180844f78` · [字段定义](../../DATASET.md)*
