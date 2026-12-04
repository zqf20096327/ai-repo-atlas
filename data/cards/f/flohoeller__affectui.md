# flohoeller/affectui

⭐ 1,095 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 个人维护

**为 AI agent 产品提供 React UI 组件库（agent 运行树、工具调用、审批等）**

面向构建 AI agent 应用的开发者：提供渲染 agent 运行状态（子代理树、工具调用、trace、handoff、审批、上下文窗口）及通用界面元素（输入、菜单、图表、插画、动效）的 React 组件。每个组件为单个 .tsx 文件、样式内联，无需 Tailwind 或 CSS 框架配置；通过 shadcn CLI 的 registry 安装，或经 MCP server 让编码助手自动添加。需要 React 19；标注 Pro 的组件不在本仓库，需另付费获取。MIT 许可，免费项共 75 个。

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

- agent 专用组件：Agent Tree、Tool Call Card、Trace Waterfall、Decision Inbox、Agent Inbox、Context Map、Agent Handoff 等
- 每个组件是单个 .tsx 文件，样式内联，无 Tailwind/CSS 配置
- 提供 MCP server 与 llms.txt，支持 Claude Code、Cursor、Codex 等自动查找并安装组件
- 内置暗色模式、无障碍支持、容器查询响应式与 prefers-reduced-motion

## 适用场景

- 为 agent 应用构建运行进度、审批与任务收件箱界面
- 展示 agent 运行的逐步成本与耗时瀑布图
- 构建带流式回答与引用的 AI 聊天界面
- 让人工在执行前审阅 agent 提议的操作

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
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 151 --> 1180
    line [410, 416, 236, 546, 687, 732, 755, 783, 806, 827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095]
```

2026-11-01 410 → 2026-12-04 1,095（+685）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d7030a474b50` · [字段定义](../../DATASET.md)*
