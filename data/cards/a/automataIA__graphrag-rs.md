# automataIA/graphrag-rs

⭐ 545 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/automataIA/graphrag-rs) · [官网](https://automataia.github.io/graphrag-rs/) · 个人维护

**给开发者用的 Rust 版 GraphRAG 工具包：文档建图检索问答**

Rust 编写的 GraphRAG 工具包，从文档构建知识图谱并支持自然语言问答，提供 CLI、Rust 库、REST 服务三种形态。流水线分七层：摄取、分块、嵌入、实体关系抽取、建图持久化、检索、回答；默认离线路径使用本地哈希嵌入与规则抽取，无需模型即可返回文本摘录，启用 llama.cpp 等本地 LLM 后可生成模型答案。检索层提供 BM25、稠密融合、HyDE、PageRank、Local/Global 搜索等选项，需 Rust 1.89+ 编译运行。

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

- CLI、Rust 库、REST 服务三种使用形态
- 默认离线路径：哈希嵌入+规则抽取，无需 LLM 即可返回摘录
- 集成本地 llama.cpp 服务器与 Ollama API 作为 LLM 后端
- 七层流水线含 Leiden 社区检测、HyDE、DRIFT 等检索选项

## 适用场景

- 对本地文档构建知识图谱并自然语言问答
- 离线环境下做无 LLM 依赖的证据检索
- 通过 REST 接口为应用提供文档检索问答服务

## 场景标签

`知识图谱` `RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: GraphRAG-rs is a Rust toolkit for retrieving evidence and answering questions over documents. Use it as a CLI, a Rus
> L5: - **Pure RAG** retrieves passages directly from text or vector indexes. The Rust library exposes BM25, and the CLI's
> L8: The default CLI workflow runs on UTF-8 text with local hash embeddings and rule-based extraction. It returns excerpt

## 星数曲线

```mermaid
xychart-beta
    title "automataIA/graphrag-rs 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-09", "2026-12-14", "2026-12-21", "2026-12-23"]
    y-axis "stars" 539 --> 546
    line [541, 540, 542, 543, 544, 545, 545]
```

2026-11-24 541 → 2026-12-23 545（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `91f299b23eea` · [字段定义](../../DATASET.md)*
