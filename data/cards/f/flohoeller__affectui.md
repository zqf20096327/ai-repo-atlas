# flohoeller/affectui

⭐ 1,322 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**为 AI Agent 产品提供的 React UI 组件库**

affectUI 是一套 React 组件库，覆盖 agent 运行（runs）、工具调用、trace 瀑布图、agent 交接、审批、上下文窗口等 agent 界面场景，也包含按钮、卡片、表单等通用组件。每个组件为单个 .tsx 文件、样式内嵌，不需要 Tailwind 或动画库；通过 shadcn CLI 安装，或通过 MCP server 让 Claude Code、Cursor、Codex 自动添加。React 19 要求，MIT 许可，另有不在仓库内的 Pro 付费条目。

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

- 每个组件为单个 .tsx 文件，样式内嵌，无 Tailwind/CSS/动画库依赖
- 提供 MCP server 与 llms.txt，供编码助手搜索并自动安装组件
- agent 专属组件：Agent Tree、Tool Call Card、Trace Waterfall、Agent Inbox、Context Map 等
- 内置暗色模式、无障碍支持、容器查询响应式与 prefers-reduced-motion

## 适用场景

- 为 agent 产品搭建运行进度、审批与决策界面
- 展示 agent 的工具调用、成本与 trace 时间线
- 构建人机协同的操作审批（human in the loop）界面
- 在 Next.js/Vite/Remix 等 React 项目中添加 AI 聊天与通用 UI 组件

## 场景标签

 · 领域:前端开发/Agent UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 782 --> 1328
    line [827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283]
```

2026-11-15 827 → 2026-12-14 1,283（+456）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c87e4831bfef` · [字段定义](../../DATASET.md)*
