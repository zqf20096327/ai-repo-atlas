# flohoeller/affectui

⭐ 1,950 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**为 AI agent 应用提供开源 React UI 组件库（75 个免费组件）**

affectUI 是面向 AI agent 应用的 React 组件库：覆盖 agent 运行、工具调用、追踪、交接、审批、上下文窗口等 agent 专属界面，同时包含输入、菜单、图表、插画等通用 UI 组件。每个组件是单个 .tsx 文件，样式内嵌，无需 Tailwind 或 CSS 框架。通过 shadcn CLI 安装，或经 MCP 服务器由 Claude Code、Cursor、Codex 自动添加；用户获得源码所有权。MIT 许可，另有不在本仓库的 Pro 付费项。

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

- 每个组件为单 .tsx 文件、样式内嵌，无需 Tailwind/CSS/动画库配置
- agent 专属组件：Agent Tree、Trace Waterfall（每步成本）、Decision Inbox、Agent Inbox、Context Map 等
- 提供 MCP 服务器与 llms.txt，Claude Code/Cursor/Codex/v0 可搜索并添加组件
- 内置暗色模式、无障碍支持、容器查询响应式与 prefers-reduced-motion

## 适用场景

- 为 agent 应用搭建任务进度、审批和工具调用界面
- 用 Claude Code 或 Cursor 通过 MCP 自动安装 UI 组件
- 构建 human-in-the-loop 的操作审批界面
- 搭建展示每步成本与耗时的 agent 追踪时间线

## 场景标签

 · 领域:前端开发/Agent UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L161: affectUI is agent-ready. Connect the **MCP server** once and Claude Code, Cursor, VS Code or Codex can search ever

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 812 --> 2053
    line [915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950]
```

2026-11-22 915 → 2026-12-21 1,950（+1,035）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `42387edf4ff3` · [字段定义](../../DATASET.md)*
