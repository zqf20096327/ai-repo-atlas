# flohoeller/affectui

⭐ 2,032 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护 · 中文 README

**为 AI agent 应用提供 React UI 组件的开源组件库**

affectUI 是一组 React 组件，渲染 agent 运行状态：运行树、工具调用、trace 瀑布、handoff、审批与上下文窗口，另含聊天、表单、图表等通用 UI。每个组件为单个 .tsx 文件、样式内联，不依赖 Tailwind 或动画库；通过 shadcn CLI 或 MCP server（供 Claude Code/Cursor/Codex 等添加）安装，MIT 许可，仓库含 75 个免费项，另有不在本仓库的 Pro 项。要求 React 19。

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

- agent 专用组件：Agent Tree、Tool Call Card、Trace Waterfall、Agent Inbox、Context Map 等
- 每个组件为单文件 .tsx，样式内联，无需 CSS 框架或动画库配置
- 内置 MCP server 与 llms.txt，供编码助手搜索并安装组件
- 支持暗色模式、无障碍、容器查询响应式与 prefers-reduced-motion

## 适用场景

- 为 agent 应用构建任务进度、审批与工具调用界面
- 展示 agent 运行的每步耗时与成本瀑布图
- 以 human-in-the-loop 方式审查 agent 提议的操作
- 为 AI 聊天产品添加流式回答与引用组件

## 场景标签

 · 领域:前端/UI 组件库

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 820 --> 2142
    line [930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032]
```

2026-11-23 930 → 2026-12-22 2,032（+1,102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5130310ce617` · [字段定义](../../DATASET.md)*
