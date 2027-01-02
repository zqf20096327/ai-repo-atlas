# warifmust/maktabah-knowledge-base

⭐ 15 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/warifmust/maktabah-knowledge-base) · 个人维护

**即插即用的伊斯兰教 RAG 知识库集合，预计算向量可导入多种向量库**

提供预计算向量嵌入的伊斯兰知识库（圣训、祈祷词、教法、经注），覆盖 Hisnul Muslim、Nawawi 40 Hadith 及 Sahih al-Bukhari 30 卷、Riyad as-Salihin 等合集，统一使用 openai/text-embedding-3-large（1024 维 Cosine）嵌入，可零重嵌入导入 Qdrant、pgvector、ChromaDB、sqlite-vec 等。每个 .jsonl.gz 包含清洗后的阿英双语文本与元数据，可用其他模型自行重嵌入。构建流程含来源校验、Vision OCR、结构感知分块与两层检索质量检查；脚本与 schema 为 MIT 许可，各知识库的版本归属记录在其 manifest 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预计算向量嵌入，导入向量库零重嵌入
- 支持 Qdrant/pgvector/ChromaDB/sqlite-vec 及任意向量库的导入脚本
- .jsonl.gz 通用格式含清洁文本与元数据，可换模型重嵌入
- 构建管线含来源校验、Vision OCR 与两层检索 QA

## 适用场景

- 为 n8n/Dify/AnythingLLM 等平台快速接入伊斯兰知识库做 RAG
- 用 LangChain/LlamaIndex 构建圣训或教法问答应用
- 在本地 SQLite（sqlite-vec）离线检索宗教文本

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Open-source, plug-and-play Islamic RAG knowledge bases (**Hadith, Dua, Fiqh, Tafsir**) with pre-computed vector embe
> L5: ## Available Knowledge Bases

## 星数曲线

```mermaid
xychart-beta
    title "warifmust/maktabah-knowledge-base 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-19", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f3ffccdd9974` · [字段定义](../../DATASET.md)*
