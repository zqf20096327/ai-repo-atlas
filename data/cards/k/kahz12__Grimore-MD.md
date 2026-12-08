# kahz12/Grimore-MD

⭐ 35 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kahz12/Grimore-MD) · 个人维护

**本地优先的 Markdown 知识库自动管理守护进程：语义索引、自动打标、问答**

监视用户文档库（Markdown、PDF、EPUB、DOCX、ODT、RTF、HTML、TXT），通过本地 LLM 自动打标签、生成摘要与层级分类，构建 SQLite+FTS5 与向量混合检索（BM25 与余弦经 RRF 融合），并在交互 shell 中对文档库流式回答带引用的问题。默认拒绝非回环地址的 LLM 调用，破坏性操作默认 dry-run，二进制格式以 sidecar 写回、不改原文件。支持 MCP、HTTP API、Obsidian 插件和 OpenAI 兼容后端。项目因硬件限制暂时暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 监视混合格式文档库，本地 LLM 自动打标、摘要与归类
- BM25+向量经 RRF 融合检索，问答带 [[Title#p.42]] 式引用
- 默认 loopback-only、--dry-run、PII 检测与 prompt-injection 中和
- MCP/HTTP API/Obsidian 插件/Graphviz 与 Canvas 导出等多入口

## 适用场景

- 在本地对个人知识库提问并保留出处引用
- 自动为 Markdown 笔记库生成标签、摘要与分类
- 导出笔记链接图为 Graphviz 或 Obsidian Canvas

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: Grimore watches your vault — **Markdown, PDF, EPUB, DOCX, ODT, RTF, HTML, TXT** — auto-tags every document, builds 
> L113: - **Cognition** — local LLM tags, summarises and files each document into one hierarchical category. Section-aware

## 星数曲线

```mermaid
xychart-beta
    title "kahz12/Grimore-MD 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-12-08"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 35, 35]
```

2026-11-08 34 → 2026-12-08 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3add627fb50a` · [字段定义](../../DATASET.md)*
