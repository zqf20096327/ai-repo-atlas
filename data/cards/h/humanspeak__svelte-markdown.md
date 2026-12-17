# humanspeak/svelte-markdown

⭐ 147 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/humanspeak/svelte-markdown) · [官网](https://markdown.svelte.page) · 组织维护

**Svelte 5 的 Markdown/HTML 渲染组件，面向 AI agent 流式输出**

为 Svelte 5 提供的 Markdown 与 HTML 渲染组件库，基于 HTMLParser2 与 Marked 解析，默认启用 URL 协议白名单与 on* 属性剥离的安全处理。针对 AI agent 输出场景提供增量解析与 LRU token 缓存的流式渲染、乱序数据包的 writeChunk 组装，以及将 markdown 与 HTML 混合渲染的能力；支持自定义 renderer、Svelte 5 snippet 内联覆盖、任意自定义 HTML 标签渲染及 Shiki/TanStack Highlight 语法高亮（可 tree-shaking）。要求 Svelte 5 与 Node.js 22+，通过 npm 安装。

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

- 流式增量解析与 LRU token 缓存，支持乱序/迟到数据包的 writeChunk 组装
- 默认 XSS 安全处理：协议白名单与 on* 处理器剥离，流式过程中同样生效
- 支持自定义 HTML 标签（如 <thinking>）路由到自有组件，snippet 优先级高于组件 renderer
- 可选语法高亮引擎（Shiki/TanStack Highlight），从核心包 tree-shaken

## 适用场景

- 在 Svelte 应用中渲染 Claude Code、Codex 等 agent 的 markdown+HTML 流式输出
- 对 LLM 输出中的自定义标签（如 tool-call、thinking）映射到自有组件
- 按 allow/deny 策略限制可渲染的 HTML 标签与 markdown 元素

## 场景标签

 · 领域:前端开发/AI 应用 UI

## 证据(README 行号)

> L32: - 📡 LLM streaming with incremental parsing and token reuse (about 2–3 ms per frame on the mixed-prose benchmark bel
> L80: Modern AI coding agents — Claude Code, Codex, agentic workflows — increasingly emit HTML alongside markdown for ric

## 星数曲线

```mermaid
xychart-beta
    title "humanspeak/svelte-markdown 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-17"]
    y-axis "stars" 145 --> 149
    line [146, 147, 148, 147, 147]
```

2026-11-18 146 → 2026-12-17 147（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `206b266f7149` · [字段定义](../../DATASET.md)*
