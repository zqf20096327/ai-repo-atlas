# humanspeak/svelte-markdown

⭐ 147 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/humanspeak/svelte-markdown) · [官网](https://markdown.svelte.page) · 组织维护

**Svelte 5 的 Markdown/HTML 渲染器组件，面向流式 AI 输出**

Svelte 5 组件库，用 HTMLParser2 + Marked 解析 Markdown 与混合 HTML 并渲染为 Svelte 组件。为流式 LLM 输出设计：增量解析与 LRU token 缓存、writeChunk 支持乱序分片重组、流式过程中持续执行 URL 与属性消毒（协议白名单、去除 on* 事件处理器）。提供 renderer 映射、Svelte 5 snippet 内联覆写、自定义 HTML 标签路由到自定义组件，以及 allow/exclude 辅助函数。要求 Svelte 5 与 Node.js 22+。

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

- LLM 流式渲染：增量解析 + LRU token 缓存，writeChunk 支持乱序/迟到分片
- 默认 XSS 消毒：javascript: 协议拦截与 on* 处理器剥离，流式期间同样生效
- 完整 TypeScript 类型与 Svelte 5 runes 兼容
- 支持 KaTeX 等 Marked 扩展及可选语法高亮（Shiki/TanStack）

## 适用场景

- 在 Svelte 应用中渲染 ChatGPT/Claude Code 等 agent 的流式 Markdown 输出
- 渲染 agent 产出的混合 Markdown+HTML 内容并防止 XSS
- 将 <tool-call>、<thinking> 等自定义标签路由到自定义组件

## 场景标签

 · 领域:前端组件/LLM 应用开发

## 证据(README 行号)

> L32: - 📡 LLM streaming with incremental parsing and token reuse (about 2–3 ms per frame on the mixed-prose benchmark bel
> L80: Modern AI coding agents — Claude Code, Codex, agentic workflows — increasingly emit HTML alongside markdown for ric

## 星数曲线

```mermaid
xychart-beta
    title "humanspeak/svelte-markdown 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-11"]
    y-axis "stars" 144 --> 149
    line [145, 146, 147, 148, 147, 147]
```

2026-11-12 145 → 2026-12-11 147（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `09c0acc84bf6` · [字段定义](../../DATASET.md)*
