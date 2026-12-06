# flohoeller/affectui

⭐ 1,137 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护 · 中文 README

**为 AI agent 应用提供展示组件的 React 组件库**

affectUI 是一套 React 组件库，覆盖 agent 场景的运行、工具调用、追踪、移交、审批、上下文窗口展示，以及聊天、图表等通用界面元素。每个组件为单个 .tsx 文件、样式内置，不依赖 Tailwind 或动画库。通过 shadcn CLI 安装，或经 MCP 服务器由 Claude Code、Cursor、Codex 自动添加。要求 React 19，支持 Next.js/Vite/Remix；标注 Pro 的条目不在本仓库内。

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

- Agent 场景组件：Agent Tree、Tool Call Card、Trace Waterfall、Decision Inbox 等
- 每个组件为单文件 .tsx，样式内置，无需 CSS 框架
- MCP 服务器与 llms.txt 支持编码助手自动查找并添加组件
- 支持暗色模式、无障碍与 prefers-reduced-motion

## 适用场景

- 为 agent 应用展示子代理树、工具调用与耗时成本追踪
- 构建人在回路的操作审批界面
- 搭建 AI 聊天界面（流式回复、引用等）
- 展示通过 MCP 连接的工具

## 场景标签

 · 领域:AI 应用开发/前端组件

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L107: - **MCP UI:** present tools connected through MCP. The protocol connection and the finished interface are separate

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 146 --> 1227
    line [236, 546, 687, 732, 755, 783, 806, 827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137]
```

2026-11-06 236 → 2026-12-06 1,137（+901）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `966f28dcde0e` · [字段定义](../../DATASET.md)*
