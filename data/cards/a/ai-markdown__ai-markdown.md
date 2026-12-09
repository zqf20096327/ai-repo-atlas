# ai-markdown/ai-markdown

⭐ 170 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 组织维护

**面向 AI 应用的流式 Markdown 渲染库（React/Vue）**

用于渲染 AI 生成回复的 Markdown 组件库，覆盖增量流式输入、KaTeX 数学公式、GFM 语法与 CJK 排版（中日韩感知解析、盘古混排间距）。核心架构分为框架无关的 @ai-markdown/core 与 @ai-markdown/engine，上层提供 React、Vue 3.5 适配器及 React+Mantine 集成（代码高亮、Mermaid 图表）。支持跨 chunk 文档协调共享脚注与链接定义，块级 memoization 复用未变更渲染结果。要求 React 19，不支持 React 18。MIT 许可，npm 安装。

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

- 增量流式解析：追加输入时复用已验证前缀，避免全量重解析
- 跨 chunk 文档协调：多个渲染器通过 documentId 共享脚注与链接/图片定义
- CJK 感知解析与可选 pangu 混排间距，数学定界符智能预处理
- 块级 memoization 复用 React 元素，流式期间子组件状态仍可更新

## 适用场景

- 为 AI 聊天界面渲染逐 token 流式输出的 Markdown 回复
- 渲染含 LaTeX 公式与化学式的模型输出
- 处理含中文排版与中英混排的 LLM 回复展示

## 场景标签

 · 领域:前端组件库/AI 应用开发

## 证据(README 行号)

> L17: > React and Vue Markdown rendering for AI responses: GFM, KaTeX math, CJK-aware parsing, incremental streaming, and
> L5: Render streaming Markdown in React and Vue, with shared parsing and document coordination. Start with the package RE

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 169 --> 171
    line [170, 170]
```

2026-11-10 170 → 2026-12-09 170（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0cf5b0a210e7` · [字段定义](../../DATASET.md)*
