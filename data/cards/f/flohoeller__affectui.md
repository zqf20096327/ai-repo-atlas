# flohoeller/affectui

⭐ 1,155 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**给开发者提供展示 agent 运行状态的 React 组件库**

一套 MIT 许可的 React 组件库，覆盖 agent 运行树、工具调用、trace 时间线、handoff、审批与聊天界面等场景，另含按钮、表单等通用 UI 组件。每个组件为单个 .tsx 文件、样式内嵌，不依赖 Tailwind 或动画库；React 19 环境，支持 Next.js/Vite/Remix。安装走 shadcn CLI、仓库复制或 MCP server（Claude Code/Cursor/Codex 可自动添加）。仓库外另有收费的 Pro 条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个组件为单文件 .tsx，样式内嵌，无需 Tailwind/CSS 配置
- 提供 agent 树、工具调用、trace（含每步成本）、handoff、审批等专用组件
- MCP server 与 llms.txt 支持编码助手搜索并添加组件
- 内置暗色模式、无障碍支持、容器查询响应式与 prefers-reduced-motion

## 适用场景

- 为 agent 应用构建运行进度、审批与工具调用界面
- 在 AI 聊天产品中实现流式回答、引用与消息操作
- 用 trace 组件展示一次 agent 运行的时间与成本分布

## 场景标签

 · 领域:前端组件库/AI 应用开发

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 486 --> 1215
    line [546, 687, 732, 755, 783, 806, 827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1155]
```

2026-11-08 546 → 2026-12-08 1,155（+609）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2785eae4e61c` · [字段定义](../../DATASET.md)*
