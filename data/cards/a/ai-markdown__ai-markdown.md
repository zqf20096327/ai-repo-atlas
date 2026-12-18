# ai-markdown/ai-markdown

⭐ 170 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 个人维护 · 中文 README

**为 AI 应用渲染流式 Markdown 的 React/Vue 组件库**

面向 AI 聊天界面等应用的 Markdown 渲染库：将累积的回答文本传入单个组件，随新文本到达复用已定块并增量更新未完成部分。支持 GFM、KaTeX 数学公式、脚注与中日韩混排，默认启用增量解析；提供共享引擎与核心包，React、Vue、Mantine 集成，Vue 适配仍在开发中。服务端渲染与构建工具要求 Node.js 22.12+，MIT 许可。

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

- 增量流式渲染：复用已定块、只更新未完成部分
- 支持 GFM、KaTeX 数学、脚注与混合 CJK 排版
- React/Vue/Mantine 多框架适配，核心与引擎框架无关
- 跨独立挂载分区共享脚注与引用定义

## 适用场景

- 在 AI 聊天应用中流式渲染模型回答
- 渲染含数学公式与中日韩混排的 Markdown 内容
- 在 React 与 Vue 项目中复用同一渲染方案

## 场景标签

 · 领域:前端组件库/AI 应用 UI

## 证据(README 行号)

> L5: Render a growing Markdown response in **React or Vue**. Pass the accumulated text for each answer to one component. 
> L58: - **Markdown for AI responses.** Render GFM, KaTeX math, footnotes and mixed CJK text. Add syntax highlighting, Mer

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 169 --> 171
    line [170, 170]
```

2026-11-19 170 → 2026-12-18 170（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `587618b2ed96` · [字段定义](../../DATASET.md)*
