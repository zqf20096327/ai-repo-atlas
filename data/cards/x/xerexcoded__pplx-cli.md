# xerexcoded/pplx-cli

⭐ 34 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/xerexcoded/pplx-cli) · [官网](https://xerexcoded.github.io/pplx-cli-landing/) · 个人维护

**开发者用终端 CLI：多供应商 LLM 问答加本地 RAG 知识库**

面向 Perplexity、NVIDIA NIM、OpenRouter 与本地 Ollama 的命令行客户端，核心是在本地笔记、聊天历史与研究资料上做证据优先检索：默认用 BGE 本地嵌入，结合 SQLite FTS5 与可选 sqlite-vec，以 Reciprocal Rank Fusion 混合排序，结果保留来源与 chunk 元数据。另有 wiki 子命令把 Markdown、文本 PDF 与抓取的网页编译成带引用的 Markdown 页面，并提供只读 MCP 工具与检索评测（Recall@k、MRR、nDCG）。Ollama 模式下拒绝联网研究与远程嵌入，回答路径要求报告证据不足而非猜测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 证据优先 RAG：BGE 嵌入 + FTS5 + RRF 混合检索，结果带来源与 chunk 定位
- wiki 子命令将本地文件与抓取网页编译为带内联引用的 Markdown 页面
- 提供只读 MCP 工具（wiki_search/wiki_read_page 等）与检索评测报告
- Ollama 本地模式禁用联网与远程嵌入，查询不静默下载模型或回退云端

## 适用场景

- 在终端用语义搜索查自己的笔记和聊天记录
- 把论文和网页整理成带引用可编辑的本地 wiki
- 完全离线环境下用本地模型做带出处的问答

## 场景标签

`RAG` `知识库管理` `语义搜索` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A command-line interface for Perplexity, NVIDIA NIM, OpenRouter, and local Ollama models with local notes, evidence-
> L7: - 🔍 **Evidence-First RAG**: Semantic and FTS retrieval across local content using BGE embeddings by default
> L50: perplexity rag "machine learning concepts"

## 星数曲线

```mermaid
xychart-beta
    title "xerexcoded/pplx-cli 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-11 34 → 2026-12-10 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b84accc78457` · [字段定义](../../DATASET.md)*
