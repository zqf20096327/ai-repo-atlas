# flohoeller/affectui

⭐ 1,779 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护 · 中文 README

**为开发者提供渲染 AI agent 运行状态的 React 组件库**

affectUI 提供 React 组件，覆盖 agent 的运行、工具调用、trace、handoff、审批与上下文等状态，以及输入、菜单、图表等通用界面元素。每个组件为单个 .tsx 文件、样式内联，无 Tailwind 与 CSS 配置；可通过 shadcn CLI 安装，也可通过其 MCP server 让 Claude Code、Cursor、Codex 等编码助手搜索并添加组件。要求 React 19，支持 Next.js/Vite/Remix 等；标注 Pro 的组件不在本仓库内。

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

- 每个组件为单文件 .tsx，样式内联，无需 Tailwind 或 CSS 配置
- 提供 MCP server 与 llms.txt，供编码助手检索与安装组件
- agent 专用组件：Agent Tree、Tool Call Card、Trace Waterfall、Agent Handoff、Decision Inbox 等
- 组件支持暗色模式、键盘访问、容器查询与 prefers-reduced-motion

## 适用场景

- 为 agent 应用展示运行进度、子 agent 树与每步成本
- 构建人在回路的审批界面，执行前审核 agent 提议的操作
- 展示 agent 工具调用活动、结果与失败信息
- 呈现通过 MCP 连接的工具界面

## 场景标签

 · 领域:AI 应用开发/前端组件库

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L161: affectUI is agent-ready. Connect the **MCP server** once and Claude Code, Cursor, VS Code or Codex can search ever

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 811 --> 1867
    line [899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779]
```

2026-11-20 899 → 2026-12-19 1,779（+880）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a95657d9887e` · [字段定义](../../DATASET.md)*
