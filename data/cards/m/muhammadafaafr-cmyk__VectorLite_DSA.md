# muhammadafaafr-cmyk/VectorLite_DSA

⭐ 3 · Python · 推送 2026-12-12 · [GitHub](https://github.com/muhammadafaafr-cmyk/VectorLite_DSA) · 个人维护

**本地向量数据库引擎：为个人文档提供混合检索**

用 Python 从零实现的本地向量数据库引擎，核心数据结构全部自写（不依赖 faiss/hnswlib/chromadb 等）：HNSW 图索引、Okapi BM25 倒排索引与加权 RRF 混合检索、Int8 标量量化（约 3.96x 压缩）、CRC32 校验的 WAL 与崩溃恢复。嵌入模型使用 BAAI/bge-small-en-v1.5（384 维）。通过 FastAPI 提供 REST API，附带零依赖 stdlib Python SDK、CLI 与 Streamlit 开发者控制台。纯 Python 内存实现，适用规模约 1 万至 5 万向量，面向个人文档与本地应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从零实现 HNSW、BM25+RRF 混合检索、Int8 量化与 WAL，核心零第三方数据结构库
- CRC32 Write-Ahead Log、原子快照检查点与墓碑超 25% 自动压缩
- FastAPI REST API、零依赖 stdlib Python SDK 与 CLI
- Streamlit 控制台含 HNSW 层金字塔、LRU 链表、HashMap 分布与基准对比

## 适用场景

- 本地个人文档的语义+关键词混合检索
- 扫描版 PDF 的 OCR 摄取与检索（需 Tesseract）
- 数据结构与算法教学参考（配套 330 页工程手册）
- 小规模向量集合（约 1 万–5 万条）的本地存储与查询

## 场景标签

`语义搜索` `向量数据库` `OCR` `模型量化` · 领域:知识与检索

## 证据(README 行号)

> L5: **A local vector database engine built from first principles in Python — featuring a from-scratch HNSW graph, Okapi 
> L27: - **Hybrid Search (BM25 + HNSW via RRF):** Combines semantic retrieval (`BAAI/bge-small-en-v1.5`, 384-D) with exact

## 星数曲线

```mermaid
xychart-beta
    title "muhammadafaafr-cmyk/VectorLite_DSA 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4feb8972ffc9` · [字段定义](../../DATASET.md)*
