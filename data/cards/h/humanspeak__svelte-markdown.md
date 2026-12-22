# humanspeak/svelte-markdown

⭐ 147 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/humanspeak/svelte-markdown) · [官网](https://markdown.svelte.page) · 组织维护

**给 Svelte 5 应用的 Markdown/HTML 渲染器，面向流式 AI 输出**

Svelte 5 组件形式的 Markdown 与 HTML 渲染器，基于 HTMLParser2 与 Marked 解析。面向渲染 AI agent 输出（Claude Code、Codex 等产生的混合 markdown+HTML）的场景：默认剥离 javascript: URL 与 on* 事件属性，流式渲染时同步执行消毒；提供 writeChunk 增量解析、乱序分片重组与 LRU token 缓存；支持自定义渲染器、Svelte 5 snippet 覆盖、自定义 HTML 标签路由及 marked 扩展（如 KaTeX）。要求 Svelte 5 与 Node.js 22+。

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

- 流式增量解析，writeChunk 支持乱序分片与 LRU token 缓存
- 默认 URL/属性消毒（协议白名单、on* 剥离），流式渲染时同步生效
- 可自定义 HTML 标签到组件的路由（如 <tool-call>、<thinking>）
- 完整的 TypeScript 类型与 marked 扩展支持

## 适用场景

- 在 Svelte 5 应用中渲染 LLM 流式返回的 markdown 回复
- 渲染 AI agent 输出的混合 markdown+HTML 内容并做 XSS 防护
- 将 <thinking> 等自定义标签渲染为自有组件
- 需要自定义渲染器或片段级覆盖的 markdown 展示场景

## 场景标签

 · 领域:前端开发/UI 组件

## 证据(README 行号)

> L3: A powerful, customizable markdown renderer for Svelte with TypeScript support. Built as a successor to the original 
> L78: ## Rendering AI Agent Output
> L80: Modern AI coding agents — Claude Code, Codex, agentic workflows — increasingly emit HTML alongside markdown for ric

## 星数曲线

```mermaid
xychart-beta
    title "humanspeak/svelte-markdown 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-22"]
    y-axis "stars" 145 --> 149
    line [146, 147, 148, 147, 147]
```

2026-11-23 146 → 2026-12-22 147（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4d08e2a6173f` · [字段定义](../../DATASET.md)*
