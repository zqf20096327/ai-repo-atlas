# mdocui/mdocui

⭐ 46 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/mdocui/mdocui) · [官网](https://mdocui.github.io) · 个人维护

**面向 LLM 开发者的 Generative UI 库：Markdoc 标签渲染交互组件**

一个 TypeScript 库，让 LLM 在输出流中以 Markdoc `{% %}` 标签语法混排 markdown 文本与交互式 UI 组件（图表、按钮、表单、表格等）。自建逐字符流式解析器，将标签切分为组件节点；注册表用 Zod 校验 props 并自动生成 system prompt。提供 core/react/ai-sdk/ag-ui/langchain/web-components/cli 七个包，React 渲染器内置 24 个组件，支持自定义与覆盖。处于 Beta 阶段，API 在次要版本间可能变化。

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

- 自建逐字符流式解析器，`{%` 分隔符可无回溯检测
- 7 个包：core/react/ai-sdk/ag-ui/langchain/web-components/cli
- 24 个内置组件，支持自定义、覆盖与 Tailwind classNames
- Zod schema 校验 props，自动生成含组件签名的 system prompt

## 适用场景

- 在 LLM 聊天界面中流式渲染图表、表单等交互组件
- 为 agent 输出构建可点击按钮与表单的 UI
- 跨框架场景用 web-components 自定义元素渲染

## 场景标签

 · 领域:LLM 应用开发/UI 渲染库

## 证据(README 行号)

> L18: Generative UI library for LLMs using Markdoc `{% %}` tag syntax inline with markdown prose.
> L82: |`@mdocui/ai-sdk`|`<MdocMessage>` for Vercel AI SDK `useChat` messages|Beta|
> L271: The core is framework-agnostic. `@mdocui/react` is one adapter — Vue, Svelte, and Angular adapters can follow the 

## 星数曲线

```mermaid
xychart-beta
    title "mdocui/mdocui 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-19 46 → 2026-12-18 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `81cd3ba9399f` · [字段定义](../../DATASET.md)*
