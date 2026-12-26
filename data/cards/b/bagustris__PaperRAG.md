# bagustris/PaperRAG

⭐ 11 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bagustris/PaperRAG) · [官网](https://paperrag.readthedocs.org) · 个人维护

**对学术 PDF 集做本地 RAG 问答的离线 CLI 工具**

面向学术 PDF 集合的本地优先 RAG 系统：对 PDF 做自适应 OCR 结构化解析，按章节切块并建 FAISS 索引，索引确定性可复现。通过 Ollama 或 llama.cpp 调用本地 LLM，全程离线。提供交互式 REPL（prompt 预设、会话导出、配置检查）、单篇论文评审模式、单次查询与结果导出（Markdown/CSV），并内置多小模型 RAG 基准比较与 LLM-as-judge 评分。以 Python 包形式通过 uv/pip 安装，需 Python 3.11。README 记录在 16GB 笔记本上默认配置索引约 2000 篇 PDF 约需 20 小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自适应 OCR 的结构化 PDF 解析与章节感知切块，FAISS 向量库
- Ollama / llama.cpp 双后端本地 LLM，完全离线
- 交互式 REPL 与单篇论文评审模式
- 内置小模型 RAG 基准比较与 LLM-as-judge 评分

## 适用场景

- 对本地论文库离线提问并得到带检索依据的回答
- 单篇论文快速评审并输出评审 Markdown
- 比较不同小模型在同一 RAG 问题集上的表现

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L4: Local-first Retrieval-Augmented Generation (RAG) system for querying academic PDF collections.
> L13: - Local LLM via Ollama and Llama.cpp — fully offline
> L102:  paperrag index -d /path/to/pdfs

## 星数曲线

```mermaid
xychart-beta
    title "bagustris/PaperRAG 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-19 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b8a3495d1b73` · [字段定义](../../DATASET.md)*
