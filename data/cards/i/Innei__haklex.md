# Innei/haklex

⭐ 50 · TypeScript · 推送 2026-12-05 · [GitHub](https://github.com/Innei/haklex) · [官网](https://haklex.innei.dev) · 个人维护 · 中文 README

**面向开发者的 AI 原生 Lexical 富文本编辑器生态**

基于 Lexical 的 monorepo 富文本编辑器生态，提供编辑、静态渲染、SSR 与服务端解析（Lexical JSON → Markdown）能力，全部源自同一 schema。AI 侧包含内置写作 agent（diff 审查浮层、流式文档编辑）、LiteXML 双向 Lexical JSON↔XML 序列化以便 LLM 以紧凑 XML 读写文档，以及无头 agent 协议与聊天面板 UI。要求 Node.js 22.18+ 与 pnpm 12，通过 git clone 后以 pnpm 构建，输出仅 ESM 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LiteXML 双向 Lexical JSON ↔ XML 序列化，供 LLM 读写结构化文档
- 内置 AI 写作 agent：diff 审查浮层、选区上下文捕获、流式文档编辑
- Static/Edit 分离与 RichRenderer 支持 SSR，无需加载编辑器运行时
- 模块化插件架构与多种富块类型（Mermaid、KaTeX、Excalidraw 等）

## 适用场景

- 在 React 应用中集成支持 AI 协作的富文本编辑器
- 在后端将 Lexical JSON 转换为 Markdown
- 让 LLM 以 XML 形式读写结构化文档内容

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  An AI-agent-native rich text editor ecosystem built on Lexical.
> L9: - **LiteXML Bridge** — Bidirectional Lexical JSON ↔ XML serialization (`@haklex/rich-litexml`) enables LLMs to read 
> L162: |`@haklex/rich-agent-core`|Headless AI agent protocol, LiteXML-backed edits, and document/session state|

## 星数曲线

```mermaid
xychart-beta
    title "Innei/haklex 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06"]
    y-axis "stars" 37 --> 51
    line [38, 42, 43, 44, 45, 47, 48, 49, 50, 50]
```

2026-11-06 38 → 2026-12-06 50（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d369c9c7c316` · [字段定义](../../DATASET.md)*
