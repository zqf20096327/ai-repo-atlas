# Simon-He95/markstream-vue

⭐ 3,077 · Vue · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Simon-He95/markstream-vue) · [官网](https://markstream.simonhe.me) · 个人维护 · 中文 README

**面向 AI 聊天的多框架流式 Markdown 渲染库**

为 Vue/Nuxt、React/Next.js、Octane、SolidJS、Svelte、Angular、Vue 2 提供流式 Markdown 渲染组件的 npm 包家族：处理 LLM token 流、SSE/WebSocket 输出下的未完成 Markdown 状态，支持 Mermaid/KaTeX 图表渐进渲染、流式代码块（stream-diffs）、虚拟滚动长文档、SSR 导入及不信任内容的 HTML 转义策略。以组件库形式集成进开发者的 AI 聊天界面，核心是框架无关的 stream-markdown-parser 与 markstream-core，另提供 npx skills add 供 agent 读取仓库技能。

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

- 覆盖 Vue/Nuxt、React/Next.js、Octane、SolidJS、Svelte、Angular、Vue 2 的多框架渲染器家族
- 两种渲染模式：虚拟窗口渲染长文档、增量批处理实现打字效果
- 支持 Mermaid/KaTeX/D2 渐进图表、流式代码块与 diff 渲染
- 提供 SSR 导入（Vite/Nuxt/VitePress）、虚拟滚动协调与 htmlPolicy="escape" 安全策略

## 适用场景

- 给 AI 聊天界面渲染逐 token 到达的流式 Markdown 回复
- 在 Nuxt/VitePress 文档站点中处理未完成的 Markdown 内容
- 在移动 WebView 中渲染长篇 AI 回答并控制内存占用

## 场景标签

 · 领域:前端组件库/AI 聊天界面

## 证据(README 行号)

> L3: Markstream is a streaming Markdown renderer family for Vue, React, Octane, SolidJS, Svelte, Angular, and Vue 2, with
> L124: |build an AI chat UI or SSE stream|AI Chat & Streaming|Performance|

## 星数曲线

```mermaid
xychart-beta
    title "Simon-He95/markstream-vue 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3062 --> 3077
    line [3065, 3066, 3063, 3064, 3065, 3066, 3067, 3066, 3067, 3068, 3069, 3071, 3069, 3075, 3076, 3076]
```

2026-12-04 3,065 → 2027-01-02 3,076（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9612ca23fb5f` · [字段定义](../../DATASET.md)*
