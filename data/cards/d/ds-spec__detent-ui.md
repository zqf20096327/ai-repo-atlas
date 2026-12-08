# ds-spec/detent-ui

⭐ 139 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ds-spec/detent-ui) · [官网](https://detentui.com) · 组织维护

**面向 AI 产品的 React 组件库：提示框、模型选择器、agent 界面**

基于 shadcn CLI 安装的 React 组件库，提供 21 个免费组件与 5 个免费块（MIT），涵盖提示输入框、模型与推理力度选择器、agent 代码变更 diff 审查、语音笔记、可解释指标卡与交互图表等；每个组件内置动效、加载/空/错误状态与 reduced-motion 支持。要求 React 19 与 Tailwind CSS v4。代码源文件落入用户项目由其自行修改。另有一次性付费的 Detent Pro，提供更多组件、整屏块与模板。通过 MCP 服务器与 llms.txt 支持编码 agent 查找与安装组件。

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

- 21 个免费组件 + 5 个免费块，MIT 许可，经 shadcn CLI 安装后源码归用户
- 面向 AI 场景的组件：prompt box、model picker、diff review、voice note
- 提供远程 MCP 服务器与 llms.txt，供 Cursor/Claude Code 等编码 agent 检索与安装组件
- 每个组件自带动效、状态（loading/empty/error）与 reduced-motion 支持

## 适用场景

- 为 AI 聊天或 agent 产品搭建前端界面
- 需要展示 agent 执行步骤并让用户审批代码变更的界面
- 用编码 agent 自动查找并安装符合需求的 UI 组件
- 构建带置信区间与可解释指标的图表页面

## 场景标签

 · 领域:前端开发/AI 应用 UI

## 证据(README 行号)

> L25: **Detent UI** is a React component library for products built on AI: prompt boxes, model pickers, diff review, voic
> L8:  Install with the shadcn CLI. The source is yours to change.
> L146: Detent is set up so Cursor, Claude Code, Codex, Copilot and other agents install the right piece with the right pr

## 星数曲线

```mermaid
xychart-beta
    title "ds-spec/detent-ui 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 125 --> 140
    line [126, 130, 139, 139]
```

2026-12-05 126 → 2026-12-08 139（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `39cf88984379` · [字段定义](../../DATASET.md)*
