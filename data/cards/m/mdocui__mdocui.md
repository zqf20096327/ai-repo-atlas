# mdocui/mdocui

⭐ 46 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mdocui/mdocui) · [官网](https://mdocui.github.io) · 个人维护

**让 LLM 输出流中嵌入交互式 UI 组件的 React 渲染库**

基于 Markdoc `{% %}` 标签语法的生成式 UI 库：LLM 在同一条流式响应中同时输出 markdown 文本与图表、表单、按钮等组件标签，由自研的逐字符流式解析器分离为文本节点与组件节点，再用 React 渲染器输出（24 个内置组件，含错误边界与动画）。提供核心解析、React 渲染、Vercel AI SDK/LangChain/AG-UI 适配包及 CLI 脚手架，组件可用 Zod schema 自定义与校验。当前为 Beta，API 可能随小版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自研逐字符流式解析器，无需回溯即可分离文本与组件节点
- 24 个内置组件（布局/交互/数据/内容），支持自定义与覆盖
- 提供 Vercel AI SDK、LangChain/LangGraph、AG-UI 适配包
- generatePrompt() 自动从组件注册表生成系统提示词

## 适用场景

- 聊天应用中让 AI 回答直接带图表和可交互表单
- 流式渲染 LLM 生成的仪表盘、行程规划等界面
- 为已有 AI SDK/LangChain 管道补充 UI 渲染层

## 场景标签

 · 领域:LLM 应用开发/前端渲染

## 证据(README 行号)

> L18: Generative UI library for LLMs using Markdoc `{% %}` tag syntax inline with markdown prose.
> L43: mdocUI borrows **only the `{% %}` tag syntax** from Markdoc. We do not use Markdoc's parser, runtime, compiler, sch
> L84: |`@mdocui/react`|React renderer, 24 default components, `useRenderer` hook|Beta|

## 星数曲线

```mermaid
xychart-beta
    title "mdocui/mdocui 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-20 46 → 2026-12-19 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `826322374a2a` · [字段定义](../../DATASET.md)*
