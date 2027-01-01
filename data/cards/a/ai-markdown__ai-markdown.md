# ai-markdown/ai-markdown

⭐ 172 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 个人维护 · 中文 README

**面向 AI 应用的流式 Markdown 渲染库（React/Vue）**

为 AI 聊天界面提供 Markdown 渲染的组件库：支持增量流式更新（每条消息传入累积文本并标记 streaming 状态）、未完成 LaTeX 公式预览、GFM、CJK 排版、未闭合链接/加粗的显示端闭合处理、跨 tool 调用共享脚注与链接。架构上分为共享 core/engine 与 React、Mantine、Vue 三层集成包，支持 React/Vue SSR，并附带 Vercel AI SDK 示例与编码 agent 文档。基准测试显示块复用（blockMemo）可降低 2 万字符 334 次更新的总耗时。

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

- 流式渲染未完成公式、闭合未完成链接/加粗（createRemendPreprocessor）
- 已完成块复用与增量解析（blockMemo，React/Vue 默认开启）
- 同一 documentId 跨 tool 调用共享脚注与链接
- 支持 React/Vue SSR 与固定集合的 remark/rehype 插件

## 适用场景

- 为 LLM 聊天应用渲染逐段到达的流式回复
- 渲染含数学公式与技术文档的模型输出
- 用 CJK 排版支持中文等东亚语言的消息展示

## 场景标签

 · 领域:前端组件库/AI 应用开发

## 证据(README 行号)

> L3: Render **streaming Markdown in React and Vue**. AI Markdown previews unfinished formulas, reuses completed blocks an
> L87: ## Why ai-markdown?

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-01"]
    y-axis "stars" 169 --> 173
    line [170, 171, 172]
```

2026-12-03 170 → 2027-01-01 172（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6c176082b7af` · [字段定义](../../DATASET.md)*
