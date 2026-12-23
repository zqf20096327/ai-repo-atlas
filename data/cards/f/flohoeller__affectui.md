# flohoeller/affectui

⭐ 2,089 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 个人维护

**面向 AI Agent 应用的 React UI 组件库，含 shadcn/MCP 安装**

affectUI 是一组 React 组件库，覆盖 Agent 运行状态展示（agent 树、tool call、trace 瀑布、handoff、审批、context map）以及通用 UI（按钮、表单、卡片等），共 75 个免费条目。每个组件是单个 .tsx 文件、样式内置，无需 Tailwind 或动画库；可通过 shadcn CLI 按注册表 URL 安装，或经 MCP 服务器由 Claude Code/Cursor/Codex 自动添加，也可直接复制源文件。要求 React 19，支持 Next.js/Vite/Remix。部分组件属 Pro 版，不在本仓库内。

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

- 组件覆盖 agent 运行、tool call、trace 成本、handoff 与审批等状态展示
- 每个组件为单个 .tsx 文件，样式内置，无 CSS 框架依赖
- 提供 MCP 服务器与 llms.txt，供 Claude Code/Cursor/Codex 搜索并安装组件
- 内置暗色模式、无障碍支持与 prefers-reduced-motion 适配

## 适用场景

- 为 Agent 应用构建任务进度、决策审批界面
- 展示多 agent 编排的树结构与各步骤成本
- 为 AI 聊天界面接入流式回答与引用组件
- 搭建 human-in-the-loop 的操作审核界面

## 场景标签

 · 领域:前端开发/Agent UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en
> L107: - **MCP UI:** present tools connected through MCP. The protocol connection and the finished interface are separate

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 815 --> 2204
    line [930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032, 2089]
```

2026-11-24 930 → 2026-12-23 2,089（+1,159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b8c0ef02b337` · [字段定义](../../DATASET.md)*
