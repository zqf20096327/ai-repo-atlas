# ai-markdown/ai-markdown

⭐ 171 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 个人维护 · 中文 README

**为 AI 应用渲染流式 Markdown 的 React/Vue 组件库**

面向 AI 应用的 Markdown 渲染组件库：将逐步到达的模型回复文本传入单个组件，增量解析并复用已完成的块、只更新未完成部分。支持 GFM、KaTeX 数学公式、脚注与中日韩混排排版，可按需启用语法高亮、Mermaid、光标与平滑显示。提供共享 core/engine 及 React、Mantine 集成包，Vue 适配器在开发中；服务端渲染与构建工具需 Node.js 22.12+。MIT 许可。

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

- 增量解析流式回复：复用已稳定块、仅更新未完成部分
- 支持 GFM、KaTeX 公式、脚注与 CJK 混排
- core/engine 与 React/Vue/Mantine 多包架构
- 跨独立挂载分区共享脚注与引用定义

## 适用场景

- AI 聊天界面中流式渲染模型回复
- 在 React 或 Vue 应用中渲染含公式与代码块的 Markdown
- 处理长回答分区块挂载时的脚注与引用共享

## 场景标签

 · 领域:AI 应用前端组件库

## 证据(README 行号)

> L5: Render a growing Markdown response in **React or Vue**. Pass the accumulated text for each answer to one component. 
> L89: |`@ai-markdown/engine`|Markdown parsing, preprocessing, incremental updates and AST transforms|
> L22: pnpm add @ai-markdown/react @ai-markdown/styles react@^19 react-dom@^19 katex

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-26", "2026-12-27"]
    y-axis "stars" 169 --> 172
    line [170, 171, 171]
```

2026-11-28 170 → 2026-12-27 171（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c93eb24d8a78` · [字段定义](../../DATASET.md)*
