# flohoeller/affectui

⭐ 1,211 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/flohoeller/affectui) · [官网](https://www.affectui.com) · 组织维护

**为 AI agent 产品开发者提供的 React 组件库**

affectUI 是一组 React 19 组件库，覆盖 agent 相关界面（agent 树、工具调用卡、trace 瀑布、handoff、审批收件箱、上下文图）以及通用 UI（按钮、表单、图表等）。每个组件是单个 .tsx 文件、样式内联，无 Tailwind/CSS 配置。通过 shadcn CLI 注册表安装，或经 MCP 服务器让 Claude Code、Cursor、Codex 搜索并添加组件。MIT 许可，仓库含 75 个免费条目，另有付费的 affectUI Pro 条目不在本仓库。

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

- 每个组件为单个 .tsx 文件，样式内联，无需 CSS 框架
- 提供 MCP 服务器与 llms.txt 供 AI 编码工具搜索和安装组件
- 组件覆盖 agent 树、工具调用、trace 成本、handoff 与审批等界面
- 内置暗色模式、prefers-reduced-motion 支持与键盘可访问性

## 适用场景

- 为 agent 应用构建任务计划、运行进度与审批界面
- 展示 agent 运行的每步耗时与成本的时间线
- 在 React 应用中集成 AI 聊天与流式回答界面

## 场景标签

 · 领域:前端开发/AI 应用 UI

## 证据(README 行号)

> L23: **UI for AI agents.** affectUI is a library of React components for what agents do – runs, tool calls, traces, hand
> L92: - **Agent-ready.** An MCP server and `llms.txt` let Claude Code, Cursor, Codex or v0 find and add items for you.
> L101: affectUI is the presentation layer of an AI product. Your application supplies runtime data, connects tools and en

## 星数曲线

```mermaid
xychart-beta
    title "flohoeller/affectui 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 710 --> 1256
    line [755, 783, 806, 827, 841, 865, 881, 899, 908, 915, 930, 947, 970, 982, 988, 997, 1001, 1027, 1071, 1095, 1126, 1137, 1155, 1173, 1211, 1211]
```

2026-11-12 755 → 2026-12-11 1,211（+456）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1a552fef4c70` · [字段定义](../../DATASET.md)*
