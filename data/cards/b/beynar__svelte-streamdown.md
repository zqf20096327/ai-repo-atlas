# beynar/svelte-streamdown

⭐ 113 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/beynar/svelte-streamdown) · [官网](https://svelte-streamdown.beynar.workers.dev/) · 个人维护

**面向 AI 流式应用渲染 Markdown 的 Svelte 组件库**

Vercel Streamdown 的 Svelte 移植版，为流式输出 Markdown 的 AI 应用提供渲染组件：支持未完结 Markdown 块的渐进解析与流式动画，带图片来源白名单和链接安全控制，提供代码高亮与复制下载、KaTeX 数学公式（可选组件）、Mermaid 图表实时渲染、复杂表格（colspan/rowspan/全屏/导出 CSV/TSV）、多级列表、脚注与行内引用弹窗等；KaTeX 为重组件需按需引入，Mermaid 由 pele 绘制而非 mermaid.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 未完结 Markdown 块的流式渐进解析与 incomplete 信号
- 图片来源白名单与链接目的地安全控制
- KaTeX 公式、Mermaid 图表实时渲染、行号代码块与表格导出
- 全部组件可经 Svelte snippets 定制，附细粒度主题系统

## 适用场景

- 为聊天类 AI 应用的流式回复渲染 Markdown
- 渲染 LLM 输出中的数学公式与 Mermaid 图表
- 需要展示行内引用来源的 AI 回答界面
- 对 AI 输出中的图片与链接做安全过滤

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A **Svelte port** of Streamdown by Vercel - an all in one markdown renderer, designed specifically for AI-powered st
> L19: Perfect for AI-powered applications that need to stream and render markdown content safely and beautifully, with su
> L26: - **Progressive Rendering**: Perfect for streaming AI responses

## 星数曲线

```mermaid
xychart-beta
    title "beynar/svelte-streamdown 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 107 --> 114
    line [108, 109, 110, 111, 112, 113, 113]
```

2026-12-04 108 → 2027-01-02 113（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `877c9ba42f94` · [字段定义](../../DATASET.md)*
