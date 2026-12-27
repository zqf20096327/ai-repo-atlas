# flohoeller/affectui

⭐ 2,535 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 个人维护

**为开发者提供渲染 AI agent 运行状态与审批流程的 React 组件库**

affectUI 是面向 AI agent 应用的 React 组件库：提供 agent 树、工具调用卡片、trace 时间线、handoff、审批收件箱、context 窗口可视化等 agent 专属组件，同时包含按钮、表单等通用 UI 组件。每个组件为单个 .tsx 文件、样式内联，无 Tailwind 或动画库依赖，通过 shadcn CLI 注册表安装，或经 MCP server 供 Claude Code、Cursor 等编码助手添加。基于 React 19，MIT 许可，另有付费 Pro 组件不在本仓库内。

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

- agent 专属组件：Agent Tree、Tool Call Card、Trace Waterfall、Decision Inbox、Context Map 等
- 每个组件为单个 .tsx 文件，样式内联，无需 Tailwind/CSS 配置
- 提供 MCP server 与 llms.txt，供编码助手检索并安装组件
- 内置暗色模式、无障碍支持、容器查询响应式与 prefers-reduced-motion 支持

## 适用场景

- 为 agent 应用构建任务进度、运行状态与审批界面
- 在 agent 界面中展示每次 LLM/工具调用的耗时与成本
- 通过 human-in-the-loop 流程让用户在执行前审核 agent 提议的操作

## 场景标签

 · 领域:前端开发/agent 应用 UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 834 --> 2689
    line [988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032, 2089, 2206, 2321, 2415, 2535]
```

2026-11-28 988 → 2026-12-27 2,535（+1,547）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aea5a5ad2ebc` · [字段定义](../../DATASET.md)*
