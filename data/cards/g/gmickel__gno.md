# gmickel/gno

⭐ 117 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gmickel/gno) · [官网](https://www.gno.sh) · 个人维护

**本地知识库检索引擎：混合搜索、引用回答，供个人与 AI 客户端使用**

面向本地文件（Markdown、代码、PDF、Office、邮件/日历/转录导出）的本地知识引擎：建立单一索引，提供关键词（BM25）、语义（向量）与混合检索，检索结果可解释、带溯源。支持自然语言提问并生成带引用的回答，无法证实的回答可拒答（--verify）。提供 CLI、Web UI、REST API、TypeScript SDK、MCP server 与 daemon 六种接口，可一键接入十个 agent 客户端。需 Bun >=1.4.1，macOS 向量检索需 Homebrew SQLite；无需 GPU、无需账号、无遥测，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 + 语义 + 混合三路检索，融合重排且可解释，支持元数据过滤
- gno ask --verify 对封闭证据包生成回答，逐条声明分类，支持率不足即拒答
- Context Capsules 编译有界证据包，基准显示减少检索调用与上下文
- 每集合的 local_only/lan/remote 出口策略，fail-closed 继承到衍生产物

## 适用场景

- 知识分散在 Markdown、代码、PDF 和邮件导出中，想统一检索
- 让编码 agent 拥有本地记忆而不把文档上传云端
- 事后需要证明结论由哪些具体文本支撑
- 把笔记或集合发布为带检索的只读 URL

## 场景标签

`AI 助手` `知识库管理` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L5: A local knowledge engine for your notes, code, PDFs, and Office docs. Hybrid search, a browsable workspace with grap
> L35: **Answers with citations.** Ask a question in natural language and get an answer built from your own documents, wit
> L37: **Six interfaces on one index.** A fast CLI, a web UI, a REST API, a TypeScript SDK, an MCP server, and a headless 

## 星数曲线

```mermaid
xychart-beta
    title "gmickel/gno 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 116 --> 118
    line [117, 117]
```

2026-11-24 117 → 2026-12-23 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6f0f0fc3d05b` · [字段定义](../../DATASET.md)*
