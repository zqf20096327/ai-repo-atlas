# ai-markdown/ai-markdown

⭐ 170 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 组织维护 · 中文 README

**为 AI 应用提供流式 Markdown 渲染的 React/Vue 组件库**

面向 AI 响应场景的前端渲染库：将流式到达的 Markdown 增量渲染到 React 与 Vue 界面，支持 GFM、KaTeX 数学公式、CJK 感知解析与 pangu 间距，块级记忆化复用未变更渲染结果，多个渲染器可通过 documentId 共享脚注与链接定义。架构上拆为 core/engine 共享包加框架适配器，另提供 Mantine 集成（代码高亮、Mermaid）。给构建 AI 聊天界面的前端开发者使用；限制包括不支持 React 18 与 React Native。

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

- 增量流式解析：追加输入时复用已验证前缀，块级记忆化复用未变更 React 元素
- KaTeX 数学与模型常见定界符（\[…\]、货币 $）的规范化预处理
- CJK 感知强调/删除线解析与可选 pangu 中西文间距
- 跨 chunk 协调：documentId 共享脚注与链接/图片引用定义

## 适用场景

- 聊天界面流式渲染大模型的 Markdown 回答
- 渲染含 LaTeX 公式与 Mermaid 图的模型输出
- 面向中文用户的 CJK 排版与中西文间距处理

## 场景标签

 · 领域:前端开发/AI 应用 UI 组件

## 证据(README 行号)

> L17: > React and Vue Markdown rendering for AI responses: GFM, KaTeX math, CJK-aware parsing, incremental streaming, and
> L27: - **Accumulated streaming input.** Pass the complete current Markdown string to one component. The engine reuses a 
> L79: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 168 --> 171
    line [170, 169, 170, 170]
```

2026-11-02 170 → 2026-12-05 170（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `24f0e9a10137` · [字段定义](../../DATASET.md)*
