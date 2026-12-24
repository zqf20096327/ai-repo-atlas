# vercel/streamdown

⭐ 5,825 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/vercel/streamdown) · [官网](https://streamdown.ai) · 组织维护

**为 AI 流式输出设计的 Markdown React 渲染组件**

react-markdown 的直接替换组件，针对 AI 模型流式输出 Markdown 的场景：处理未结束/不完整的 Markdown 块，提供 GFM 表格、KaTeX 数学公式、Mermaid 图表、Shiki 代码高亮与安全渲染。作为独立 npm 包安装，可配合 AI SDK 在 React 应用中使用，也可为 AI Elements Message 组件提供渲染能力。使用需在 Tailwind globals.css 配置 @source，样式依赖 shadcn/ui 设计变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对流式场景解析未终止的 Markdown 块（remend）
- 支持 GFM 表格、KaTeX 公式、Mermaid 图表、Shiki 高亮
- 内置 rehype-harden 安全渲染与 memoized 性能优化
- 提供 streamdown/core 无原始 HTML 入口与 fallbackComponent

## 适用场景

- 在聊天界面中流式渲染 AI 回复的 Markdown
- 替换现有 react-markdown 组件以支持流式内容
- 渲染含代码高亮、公式与图表的模型输出

## 场景标签

 · 领域:前端组件/AI 应用开发

## 证据(README 行号)

> L3: A drop-in replacement for react-markdown, designed for AI-powered streaming.
> L11: Streamdown powers the AI Elements Message component but can be installed as a standalone package for your own strea
> L16: - 🔄 **Streaming-optimized** - Handles incomplete Markdown gracefully

## 星数曲线

```mermaid
xychart-beta
    title "vercel/streamdown 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5776 --> 5829
    line [5780, 5786, 5789, 5790, 5791, 5792, 5797, 5799, 5801, 5802, 5803, 5804, 5807, 5810, 5812, 5813, 5815, 5816, 5825, 5824, 5822, 5824, 5825, 5825]
```

2026-11-25 5,780 → 2026-12-24 5,825（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8c0674d6850a` · [字段定义](../../DATASET.md)*
