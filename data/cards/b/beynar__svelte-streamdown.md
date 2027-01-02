# beynar/svelte-streamdown

⭐ 113 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/beynar/svelte-streamdown) · [官网](https://svelte-streamdown.beynar.workers.dev/) · 个人维护

**面向 AI 流式应用的开源 Svelte Markdown 渲染组件库**

Vercel Streamdown 的 Svelte 移植版，为流式 AI 应用提供一体化 Markdown 渲染：支持未完结 Markdown 块的渐进解析、token/block 流入动画与流中块的 incomplete 信号与自滚动容器；内置代码高亮（@tanstack/highlight）、复制/下载、KaTeX 数学公式（opt-in 组件）、Mermaid 图实时渲染、复杂表格（复制导出 MD/HTML/CSV/TSV、全屏）、GitHub Alert、脚注与内联引用弹窗；提供图片/链接安全控制与组件级自定义主题，通过 npm/pnpm/yarn 安装。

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
- KaTeX 数学、Mermaid 图、复杂表格与脚注等富 Markdown 支持
- 图片来源白名单与链接安全控制
- 全组件可用 Svelte snippet 自定义并支持主题化

## 适用场景

- 在 Svelte 应用中流式渲染 LLM 回复的 Markdown
- 渲染含数学公式与 Mermaid 图的 AI 生成内容
- 为 AI 聊天界面添加可复制的代码块与内联引用弹窗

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `bb6afa28f437` · [字段定义](../../DATASET.md)*
