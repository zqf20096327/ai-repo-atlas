# flohoeller/affectui

⭐ 1,137 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**面向 AI agent 应用的 React UI 组件库：可视化运行、工具调用与审批**

affectUI 是一个开源 React 组件库，针对 AI agent 界面提供 agent 树、工具调用卡片、trace 时间线、handoff、审批与上下文窗口可视化等组件，同时包含按钮、表单、图表等通用 UI 组件。每个组件为单个 .tsx 文件、样式内置，无需 Tailwind 或 CSS 配置。可通过 shadcn CLI 的 registry URL 安装，也可由 Claude Code、Cursor、Codex 等编码助手经 MCP 服务器检索并添加组件。MIT 许可，仓库含 75 个免费组件，另有 Pro 付费部分不在仓库内。要求 React 19。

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

- agent 专属组件：agent 树、工具调用、trace 时间线、handoff、审批收件箱、上下文窗口 treemap
- 每个组件为单个 .tsx 文件，样式内置，无需 Tailwind/CSS 配置
- MCP 服务器与 llms.txt 支持编码助手检索和安装组件
- 内置暗色模式、无障碍支持、容器查询与 prefers-reduced-motion

## 适用场景

- 为 agent 应用构建运行状态、子 agent 编排与成本展示界面
- 实现人在环中的动作审批与决策收件箱
- 用 MCP 让 Claude Code/Cursor 自动为项目添加组件
- 搭建 AI 聊天界面的输入框、流式回答与引用组件

## 场景标签

 · 领域:AI 应用前端/开发工具

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `72491a3c19bc` · [字段定义](../../DATASET.md)*
