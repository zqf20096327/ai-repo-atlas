# flohoeller/affectui

⭐ 1,239 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 个人维护

**面向 AI agent 开发者的 React 组件库：呈现运行、工具调用与审批**

一套 React 组件库，用于渲染 agent 应用的界面：agent 树、工具调用卡片、trace 时间线、handoff、审批收件箱，以及按钮、表单、图表等通用组件。每个组件为单个 .tsx 文件、样式内嵌，无需 Tailwind 或 CSS 配置。通过 shadcn CLI 的 registry URL 安装，或经 MCP 服务器由 Claude Code、Cursor、Codex 等工具自动添加，安装后为用户自有源码。仓库收录 75 个免费条目，另有 Pro 部分不在本仓库。要求 React 19。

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

- agent 专属组件：agent 树、tool call 卡片、trace 瀑布（含每步成本）、handoff、审批/决策收件箱
- 每个组件为单一 .tsx 文件、样式内嵌，无 CSS 框架与动画库依赖
- 提供 MCP 服务器与 llms.txt，供 Claude Code/Cursor/Codex/v0 搜索并添加组件
- 内建暗色模式、可访问性支持与容器查询响应式适配

## 适用场景

- 为 agent 应用构建运行进度、任务计划与人工审批界面
- 展示 agent 的工具调用、子 agent 树与成本/耗时 trace
- 用 AI 编码助手通过 MCP 自动搜索并安装组件
- 搭建 AI 聊天界面：输入框、流式回答、引用与回复操作

## 场景标签

 · 领域:前端开发/AI agent UI 组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 738 --> 1284
    line [783, 806, 827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239]
```

2026-11-13 783 → 2026-12-12 1,239（+456）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0cbe5e6f00ed` · [字段定义](../../DATASET.md)*
