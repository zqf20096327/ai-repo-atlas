# ai-markdown/ai-markdown

⭐ 170 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 组织维护

**为 AI 应用提供流式 Markdown 渲染的前端库**

面向 AI 聊天等场景的 Markdown 渲染库，解决流式输出中途解析的中间状态问题：增量复用已验证前缀、块级 memoization、跨 chunk 共享脚注与链接引用。支持 GFM、KaTeX 数学公式、CJK 感知解析与盘古空格、流式光标与逐字打字机效果、XSS 双重防护。提供 React/Vue 适配器与共享的 core/engine 包，React 侧另有 Mantine 集成（代码高亮、Mermaid 图）。MIT 许可，npm 安装，KaTeX 为必需 peer 依赖。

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

- 流式输入的增量解析：追加时复用已验证前缀，否则全量解析
- 跨 chunk 协调：AIMarkdownDocuments 通过 documentId 共享脚注与引用定义
- CJK 感知解析、全角标点截断的裸 URL 与可选盘古空格
- GFM、KaTeX 数学（含货币符号与括号定界符预处理）、Mermaid 图表

## 适用场景

- 为 AI 聊天界面渲染流式 Markdown 回答
- 渲染含 LaTeX 公式与代码高亮的技术问答内容
- 处理中日韩混排文本的排版与空格

## 场景标签

 · 领域:AI 应用前端/开发工具

## 证据(README 行号)

> L17: > React and Vue Markdown rendering for AI responses: GFM, KaTeX math, CJK-aware parsing, incremental streaming, and
> L23: An AI response changes while the user reads it. A fence may be incomplete, a citation definition may arrive after i
> L25: ai-markdown addresses those concerns at distinct layers:

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 169 --> 171
    line [170, 170]
```

2026-11-19 170 → 2026-12-18 170（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `81aba9984852` · [字段定义](../../DATASET.md)*
