# bicardinal/brinicle

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/bicardinal/brinicle) · [官网](https://brinicle.bicardinal.com) · 个人维护

**低内存生产环境的磁盘优先 C++ HNSW 向量检索引擎**

brinicle 是一个磁盘优先的 HNSW 检索引擎，提供 Python API 与 C++ HTTP 服务两种形态，覆盖向量检索、结构化商品检索、混合检索与自动补全四类负载。核心机制：词法信号与语义向量编码进同一数值表示并经单一 HNSW 图检索，支持流式 ingest、insert/upsert/delete、压缩重建与图优化；可选 8-bit 量化压缩搜索并精确保留距离。面向低内存生产环境，提供 PyPI 包与 Docker 镜像（x86-64 + AVX2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个引擎（VectorEngine/ItemSearchEngine/AutocompleteEngine）共享同一 init-ingest-finalize-search 生命周期
- 词法、语义、混合检索共用单一 HNSW 索引，alpha 参数控制三者切换
- 可选 sq8 量化压缩搜索：图遍历读 8-bit 副本、浮点向量精确重打分
- 库与容器读写相同索引文件，可进程内构建、容器化服务

## 适用场景

- 低内存服务器上部署向量检索/RAG 召回
- 商品目录的词法-语义混合搜索
- 为查询框搭建低内存自动补全与查询建议
- 256MB 内存容器中运行向量检索

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: brinicle is a disk-first HNSW retrieval engine for vector search, structured item search, hybrid search, and autoco
> L56: * Vector search benchmark: compares brinicle with Chroma, Weaviate, Milvus, Qdrant, FAISS, and hnswlib on vector se

## 星数曲线

```mermaid
xychart-beta
    title "bicardinal/brinicle 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-29", "2026-12-21"]
    y-axis "stars" 100 --> 104
    line [101, 102, 103, 103]
```

2026-11-14 101 → 2026-12-21 103（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `df08596deb96` · [字段定义](../../DATASET.md)*
