# ai-markdown/ai-markdown

⭐ 171 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 个人维护 · 中文 README

**给 AI 聊天应用提供的流式 Markdown 渲染组件库**

面向 React 与 Vue 的 Markdown 渲染组件，专门处理 AI 模型逐字生成中的消息展示：未完成的公式可即时排版，已完成的代码块被缓存复用、仅解析新增部分以保持长消息渲染速度，工具卡分割的消息可共享脚注与链接。支持 GFM、KaTeX、脚注与中英混排，代码高亮、Mermaid、图片预览等为可选组件。以多个 npm 包分发，另有框架无关的 engine 与 core 包供 Node.js 使用。不支持添加其他 remark/rehype 插件。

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

- 增量解析：完成块缓存复用，仅解析新增文本（README 附性能测量数据）
- 未完成 LaTeX 公式随流式输入即时排版
- 一条消息多段共享脚注与链接（AIMarkdownDocuments）
- React 与 Vue 共用同一引擎，语法与选项一致

## 适用场景

- AI 聊天界面流式渲染模型回复
- 渲染含数学公式与代码高亮的技术问答内容
- 优化长消息流式输出时的渲染性能

## 场景标签

 · 领域:前端组件/LLM 应用界面

## 证据(README 行号)

> L5: A Markdown component for **React and Vue** that displays a message while an AI model is still writing it. It preview
> L98: |`@ai-markdown/engine`|Markdown parsing, preprocessing, incremental updates and AST transforms|

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-26", "2026-12-29"]
    y-axis "stars" 169 --> 172
    line [170, 171, 171]
```

2026-11-30 170 → 2026-12-29 171（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `61d1c2eadb7b` · [字段定义](../../DATASET.md)*
