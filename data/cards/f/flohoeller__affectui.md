# flohoeller/affectui

⭐ 3,014 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**为开发者提供展示 agent 运行状态的 React 组件库**

affectUI 是面向 AI agent 的 React 组件库，覆盖 agent 树、工具调用、执行轨迹、handoff、审批与上下文窗口等展示场景，也含通用 UI 组件（按钮、卡片、表单等）。每个组件是单个 .tsx 文件、样式内联，不依赖 Tailwind 或动画库。通过 shadcn CLI 安装，或经 MCP server 由 Claude Code、Cursor、Codex 等编程助手检索添加。仓库提供 75 个免费组件，另有 Pro 付费部分不在本仓库内。要求 React 19。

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

- agent 专属组件：agent 树、工具调用卡、轨迹瀑布图、审批收件箱等实时状态组件
- 每个组件为单个 .tsx 文件，样式内联，无需 Tailwind/CSS 配置
- 提供 MCP server 与 llms.txt，供编程助手检索并安装组件
- 内置暗色模式、可访问性与 prefers-reduced-motion 支持

## 适用场景

- 为 agent 产品构建任务进度、决策与审批界面
- 展示多 agent 编排树与每步成本、耗时轨迹
- 通过 MCP 让 Claude Code/Cursor 自动查找并添加组件

## 场景标签

 · 领域:AI agent 开发工具/前端组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L91: - **Made for agents.** Components for what agents actually do: trees of sub-agents, tool calls, traces with cost pe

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f5a410b15413` · [字段定义](../../DATASET.md)*
