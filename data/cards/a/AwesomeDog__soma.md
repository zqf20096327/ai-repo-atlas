# AwesomeDog/soma

⭐ 20 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AwesomeDog/soma) · [官网](https://awesomedog.github.io/soma/) · 个人维护

**本地离线的语义搜索引擎：自然语言检索自己的文件**

单二进制的本地知识库搜索引擎，对用户选定的文件夹做扫描、抽取（PDF/Office/EPUB/OCR/音视频转录）、分块嵌入，索引存入本地 SQLite（全文+sqlite-vec 向量）。检索提供三种模式：BM25 词法、纯向量、以及本地 LLM 查询扩展+HyDE+RRF 融合+重排的混合检索。通过 CLI、内置 Web UI（localhost:8181）或 HTTP API 使用，支持 JSON/CSV/Markdown 输出供脚本与 agent/RAG 管道调用。限制：多媒体功能需 24 GB 内存；HTTP 服务无鉴权，仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25 + 密集向量 + HyDE，RRF 融合并由本地 LLM 重排
- 本地运行 EmbeddingGemma、Qwen3 reranker/VL/ASR（经 llama.cpp），全程离线
- 单 GraalVM 原生二进制，无 Python/Docker/向量数据库服务，支持气隙部署
- HTTP API 镜像 CLI 子集，JSON/CSV/MD 输出面向 agent 与 RAG 场景

## 适用场景

- 用自然语言检索 Obsidian/Logseq 等个人笔记库
- 在几百篇 PDF 论文与笔记中按语义查找
- 转录会议/播客音视频后检索原话内容
- 为本地 AI agent 搭建无需向量数据库的私有检索后端

## 场景标签

`语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L48: - 🧠 **Understands meaning, not just strings** — local LLM query expansion, dense embeddings, HyDE, and an LLM reran
> L64: |**Local models only**|EmbeddingGemma, Qwen3 reranker, Qwen3-VL, Qwen3-ASR — all run locally through `llama.cpp`|
> L300: - 🤖 **Local RAG for AI agents** — a private retrieval backend with JSON output and an HTTP API, no vector DB to op

## 星数曲线

```mermaid
xychart-beta
    title "AwesomeDog/soma 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16 --> 21
    line [17, 18, 17, 18, 19, 20, 20]
```

2026-11-24 17 → 2026-12-23 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e12710de7b74` · [字段定义](../../DATASET.md)*
