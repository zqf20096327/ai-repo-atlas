# AliRazaSaqib/blockquilt

⭐ 3 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AliRazaSaqib/blockquilt) · [官网](https://blockquilt.vercel.app) · 个人维护

**React 组件库：将 LLM 输出的 JSON 安全渲染为无障碍 UI**

面向 React/Next.js 的生成式 UI 组件库：LLM 以 JSON 返回图表、表格、表单等 15 种块，经 Zod 校验后渲染为 Tailwind v4 组件；字符串一律按文本处理、禁用 dangerouslySetInnerHTML、链接白名单、剥离未知 props，并提供流式部分 JSON 解析与 WAI-ARIA 无障碍支持。零 React/Zod 之外的运行时依赖，约 23 kB min+gzip，通过 npm 分发。限制：仅支持 React，不支持模型驱动状态或 Vue/Svelte 等框架。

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

- 15 种受审块词汇表，逐块校验，单个坏块不破坏整个响应
- 无 dangerouslySetInnerHTML、链接白名单、剥离 onClick/style/className
- 流式部分 JSON 解析器，块完成即渲染
- axe 测试与 WCAG AA 对比度校验的无障碍组件

## 适用场景

- 聊天/agent 应用中把模型回答渲染为图表、表格等真实 UI
- 防止提示注入导致渲染任意 HTML 的场景
- 需要符合无障碍标准的 AI 界面输出

## 场景标签

 · 领域:LLM 基础设施/前端渲染

## 证据(README 行号)

> L5: Let an LLM answer with real UI (charts, tables, forms, cards) by returning JSON.
> L6: blockquilt validates every block and renders accessible React + Tailwind components.
> L33: - **Provider-agnostic.** Works with Anthropic, OpenAI, the Vercel AI SDK, or anything that produces text.

## 星数曲线

```mermaid
xychart-beta
    title "AliRazaSaqib/blockquilt 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `36351356c037` · [字段定义](../../DATASET.md)*
