# DearVa/LiveMarkdown.Avalonia

⭐ 191 · C# · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/DearVa/LiveMarkdown.Avalonia) · 个人维护 · 中文 README

**给 Avalonia 应用提供的实时 Markdown 流式渲染控件**

面向 Avalonia 桌面应用的 Markdown 渲染控件库，通过 ObservableStringBuilder 事件增量更新视觉树，实现流式内容的实时渲染，定位场景为大模型输出的动态展示。功能覆盖表格、代码块语法高亮（TextMateSharp）、异步图片加载、跨元素文本选择、文本搜索高亮，LaTeX、SVG、Mermaid 图表通过可选 NuGet 子包启用；渲染管线可注册自定义节点扩展。提供流式文本淡入动画配置，暂不支持 HTML。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于事件增量更新的实时流式 Markdown 渲染
- LaTeX/RaTeX 数学公式与 24 种 Mermaid 图表原生渲染（可选子包）
- 代码块语法高亮（TextMateSharp）与异步图片加载（在线/本地/avares）
- 可扩展的 Markdown 管线与自定义节点注册

## 适用场景

- 在 Avalonia 聊天应用中流式渲染 LLM 输出
- 渲染含公式和图表的技术文档界面
- 给 Markdown 内容加搜索高亮与可选中文本

## 场景标签

 · 领域:开发者工具/UI 组件

## 证据(README 行号)

> L5: **High performance, real-time Markdown renderer for AI/LLM**
> L18: `LiveMarkdown.Avalonia` is a High-performance Markdown viewer for Avalonia applications.
> L20: updating, **especially when streaming large model outputs**.

## 星数曲线

```mermaid
xychart-beta
    title "DearVa/LiveMarkdown.Avalonia 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-28", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-18"]
    y-axis "stars" 184 --> 192
    line [185, 186, 187, 188, 189, 190, 191, 191]
```

2026-11-19 185 → 2026-12-18 191（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `594b660b30e0` · [字段定义](../../DATASET.md)*
