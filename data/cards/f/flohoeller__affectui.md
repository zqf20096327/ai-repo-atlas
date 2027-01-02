# flohoeller/affectui

⭐ 3,271 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**AI agent 界面的 React 组件库，覆盖运行树/工具调用/审批**

affectUI 是一组 React 组件库，为 agent 相关界面提供 Agent Tree、Tool Call Card、Trace Waterfall、Decision Inbox、Agent Inbox、Context Map 等组件，同时包含按钮、卡片、表单等通用 UI 组件。每个组件为单个 .tsx 文件、样式内嵌，不依赖 Tailwind 或动画库。组件通过 shadcn CLI 安装，或经 MCP server 由 Claude Code、Cursor、Codex 添加。仓库收录 75 个免费条目，Pro 条目不在仓库内。要求 React 19。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 专用组件：运行树、工具调用卡、trace 时间线、审批收件箱
- 每个组件为单个 .tsx 文件，无需 Tailwind/CSS 配置/动画库
- MCP server 与 llms.txt 支持 Claude Code/Cursor/Codex 自动查找添加
- 支持暗色模式、键盘可访问性与 prefers-reduced-motion

## 适用场景

- 为 agent 应用构建运行进度、审批与工具调用界面
- 搭建带流式回答与引用的 AI 聊天界面
- 展示 agent 运行中每步 LLM/工具调用的耗时与成本
- 复用通用 React 组件搭建常规应用界面

## 场景标签

 · 领域:前端开发/Agent UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 886 --> 3397
    line [1095, 1126, 1137, 1155, 1173, 1211, 1239, 1261, 1283, 1322, 1552, 1597, 1712, 1779, 1881, 1950, 2032, 2089, 2206, 2321, 2415, 2535, 2786, 3014, 3125, 3188, 3188]
```

2026-12-04 1,095 → 2027-01-02 3,188（+2,093）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d73c82de9169` · [字段定义](../../DATASET.md)*
