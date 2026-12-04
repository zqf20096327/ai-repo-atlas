# Innei/haklex

⭐ 50 · TypeScript · 推送 2026-11-30 · [GitHub](https://github.com/Innei/haklex) · [官网](https://haklex.innei.dev) · 个人维护 · 中文 README

**基于 Lexical 的富文本编辑器生态，内置 AI 写作 agent 协议**

面向开发者的 monorepo 编辑器生态：核心编辑器、静态渲染器、服务端无头解析（Lexical JSON → Markdown）、插件与扩展以多个 @haklex/* 包组织。AI 侧提供 LiteXML 双向序列化（Lexical JSON ↔ XML，供 LLM 读写结构化文档）、无头 agent 协议、diff 审阅面板与聊天 UI。支持静态/编辑分离做 tree-shaking、SSR 渲染、三种排版预设与明暗配色。从源码以 pnpm 构建，仅输出 ESM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LiteXML 双向 Lexical JSON ↔ XML 序列化，token 紧凑供 LLM 读写文档
- rich-ext-ai-agent：diff 审阅浮层、选区上下文捕获、流式文档编辑
- 静态/编辑分离 + RichRenderer SSR 渲染，无头包支持服务端转 Markdown
- 丰富块类型：Mermaid、KaTeX、Excalidraw、代码高亮、嵌入卡片等

## 适用场景

- 在 React 应用中嵌入支持 AI 协作的富文本编辑器
- 服务端将 Lexical JSON 转换为 Markdown
- 让 LLM 通过 LiteXML 格式读取和编辑结构化文档
- 构建博客/文档/评论等不同排版场景的内容编辑与展示

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  An AI-agent-native rich text editor ecosystem built on Lexical.
> L8: - **AI Agent Integration** — Built-in AI writing agent with LiteXML serialization, diff review overlay, selection-aw
> L13: - **Server-Side Parsing** — `@haklex/rich-headless` provides a zero-React node registry for backend use (Lexical JS

## 星数曲线

```mermaid
xychart-beta
    title "Innei/haklex 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04"]
    y-axis "stars" 37 --> 51
    line [42, 38, 42, 43, 44, 45, 47, 48, 49, 50, 50]
```

2026-11-01 42 → 2026-12-04 50（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `6a4238b1cd04` · [字段定义](../../DATASET.md)*
