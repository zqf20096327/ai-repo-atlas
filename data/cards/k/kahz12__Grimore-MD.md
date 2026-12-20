# kahz12/Grimore-MD

⭐ 35 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/kahz12/Grimore-MD) · 个人维护

**本地优先的 Markdown 知识库自动管理守护进程**

监听文档库（Markdown、PDF、EPUB、DOCX 等 8 种格式），用本地 LLM 自动打标签、生成摘要与层级分类，构建 SQLite FTS5 + 向量的混合语义索引，并以 BM25 与余弦相似度 RRF 融合检索回答带引用的问题。默认拒绝非回环地址的 LLM 调用，含 PII 检测、提示注入中和与 git 快照。需 Python 3.11+ 与 Ollama；项目因作者硬件限制暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种格式适配器 + 两级哈希变更检测，未变文档重扫零开销
- 混合检索：BM25 与向量余弦经 RRF 融合，单侧可用时降级
- 按 category/tag/format 过滤提问，Oracle 仅引用过滤后内容
- 只读 stdio MCP 与 Obsidian 插件作为终端之外的入口

## 适用场景

- 让 AI 自动为我的 Obsidian/Markdown 笔记库打标签和分类
- 在完全本地环境下向自己的文档库提问并获取带出处回答
- 在 Termux/Android 上管理轻量知识库

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: Grimore watches your vault — **Markdown, PDF, EPUB, DOCX, ODT, RTF, HTML, TXT** — auto-tags every document, builds 
> L119: - **Cognition** — local LLM tags, summarises and files each document into one hierarchical category. Section-aware
> L126: Local-first by construction: with `cognition.allow_remote = false` (the default), LLM calls are rejected unless th

## 星数曲线

```mermaid
xychart-beta
    title "kahz12/Grimore-MD 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-20"]
    y-axis "stars" 34 --> 37
    line [35, 36, 35, 35]
```

2026-11-21 35 → 2026-12-20 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `275179438a32` · [字段定义](../../DATASET.md)*
