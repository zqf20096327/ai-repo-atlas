# humanspeak/svelte-markdown

⭐ 150 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/humanspeak/svelte-markdown) · [官网](https://markdown.svelte.page) · 组织维护

**面向 Svelte 5 的 Markdown/HTML 渲染组件，用于流式呈现 AI 输出**

Svelte 5 组件库，将 Markdown 与混合 HTML 渲染为 Svelte 组件，默认启用 URL 协议白名单与 on* 事件剥离的净化。针对 LLM 流式输出提供增量解析、LRU token 缓存与 writeChunk 乱序分块组装；支持自定义渲染器、Svelte 5 snippet 内联覆盖、KaTeX 等扩展及可选代码高亮。要求 Svelte 5 与 Node.js 22+，经 npm 安装。前身是 Pablo Berganza 的 svelte-markdown，现由 Humanspeak 维护。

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

- 流式渲染：增量解析 + token 复用，writeChunk 支持乱序/迟到分块
- 默认 XSS 净化：协议白名单、on* 处理器剥离，流式过程中同样生效
- 支持 Markdown 与混合 HTML 混排，自定义 HTML 标签可映射到用户组件
- LRU token 缓存避免重复解析已见内容

## 适用场景

- 在 Svelte 应用中流式渲染 Claude Code / ChatGPT 等 agent 输出
- 渲染含表格、SVG 等混合 HTML 的 AI 生成报告
- 按白名单限制可渲染的 HTML 标签以提高安全性

## 场景标签

 · 领域:前端组件/LLM 应用开发

## 证据(README 行号)

> L3: A powerful, customizable markdown renderer for Svelte with TypeScript support. Built as a successor to the original 
> L32: - 📡 LLM streaming with incremental parsing and token reuse (about 2–3 ms per frame on the mixed-prose benchmark bel

## 星数曲线

```mermaid
xychart-beta
    title "humanspeak/svelte-markdown 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-23", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 146 --> 151
    line [148, 147, 148, 149, 150, 150]
```

2026-12-03 148 → 2027-01-02 150（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `04db45e4eb0f` · [字段定义](../../DATASET.md)*
