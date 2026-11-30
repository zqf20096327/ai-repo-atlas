# ai-markdown/ai-markdown

⭐ 170 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 组织维护 · 中文 README

**面向 AI 应用的流式 Markdown 渲染库（React/Vue）**

为 AI 聊天/生成式应用设计的 Markdown 渲染库，解决流式增量输出下的渲染问题：基于已验证前缀的增量解析、块级缓存复用、跨 chunk 的脚注与链接定义共享、流式光标与逐字平滑输出。支持 GFM、KaTeX 数学公式（含模型常见定界符归一化）、CJK 感知解析与可选盘古间距、双向 XSS 防护与自定义组件。以 npm 多包形式发布：React/Vue 适配器、Mantine 集成、共享 core/engine。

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

- 流式输入的增量解析与块级 React 元素缓存
- AIMarkdownDocuments 跨 chunk 共享脚注/链接/图片引用
- KaTeX 数学渲染与 CJK 感知定界解析、可选 pangu 间距
- 提供 React、Vue 3.5 与 Mantine 三套集成包

## 适用场景

- AI 聊天应用中渲染逐 token 流式返回的 Markdown 回复
- 渲染含 LaTeX 公式和中英混排的模型输出
- 分块传输的聊天消息间共享脚注与链接定义

## 场景标签

 · 领域:AI 应用前端/渲染库

## 证据(README 行号)

> L17: > React and Vue Markdown rendering for AI responses: GFM, KaTeX math, CJK-aware parsing, incremental streaming, and
> L27: - **Accumulated streaming input.** Pass the complete current Markdown string to one component. The engine reuses a 

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 168 --> 171
    line [169, 170, 169, 170, 170]
```

2026-10-28 169 → 2026-11-30 170（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bbdbc3feacf1` · [字段定义](../../DATASET.md)*
