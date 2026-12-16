# flohoeller/affectui

⭐ 1,552 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 个人维护

**给开发 AI 应用的开发者提供 agent 界面 React 组件库**

affectUI 是一套 React 组件库，用于渲染 agent 的运行状态：agent 树、工具调用、trace 瀑布、任务交接、审批队列、上下文窗口占用等，另含按钮、表单、图表等常规 UI 组件。每个组件是单个 .tsx 文件、样式内联，不依赖 Tailwind 或动画库，通过 shadcn CLI 注册表安装，或经自带 MCP 服务器由 Claude Code、Cursor、Codex 等编码助手搜索添加。要求 React 19；部分组件（标 Pro）不在本仓库免费范围内。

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

- 针对 agent 场景的组件：agent 树、工具调用卡、trace 时间线、handoff、审批收件箱、上下文树图
- 每个组件为单个 .tsx 文件，样式内联，无 Tailwind/CSS 配置
- 提供 MCP 服务器与 llms.txt，编码助手可搜索并添加组件
- 内置深色模式、无障碍支持、响应式容器查询与 prefers-reduced-motion 处理

## 适用场景

- 为 agent 应用搭建运行监控界面：任务进度、每步成本、审批流
- 实现 human-in-the-loop 的操作审批界面
- 为 AI 聊天产品添加输入框、流式回答、引用等组件
- 展示通过 MCP 连接的工具及其调用过程

## 场景标签

 · 领域:AI 应用开发/前端组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 770 --> 1623
    line [841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552]
```

2026-11-17 841 → 2026-12-16 1,552（+711）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `bc295684b7da` · [字段定义](../../DATASET.md)*
