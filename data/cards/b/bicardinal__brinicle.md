# bicardinal/brinicle

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/bicardinal/brinicle) · [官网](https://brinicle.bicardinal.com) · 个人维护

**面向低内存生产环境的磁盘优先 C++ 向量检索引擎**

brinicle 提供磁盘优先的 HNSW 检索引擎，覆盖向量搜索、结构化商品搜索、混合搜索与自动补全四类场景，通过 Python API 或 C++ HTTP 服务两种形态交付。核心设计为流式逐条写入、低内存索引与查询，可选 8-bit 量化压缩搜索并做精确重打分；ItemSearchEngine 将词法与语义信号编码进同一 HNSW 图，alpha 参数控制词法/语义配比。提供 PyPI 包、Docker 镜像与源码构建；Docker 镜像要求 x86-64 AVX2 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类引擎（VectorEngine/ItemSearchEngine/AutocompleteEngine）共享 init/ingest/finalize/search 生命周期
- 磁盘优先 HNSW 设计，低 RAM 索引与查询，支持流式逐条写入
- 可选 sq8 量化压缩搜索，图遍历用 8-bit 拷贝、浮点向量精确重打分
- 词法/语义/混合搜索共用一个 HNSW 图，alpha 在建图时生效

## 适用场景

- 低内存生产环境部署向量搜索与 RAG 检索
- 商品目录的结构化、语义或混合搜索
- 为搜索框接入查询建议与自动补全
- Python 进程内建索引、容器化 HTTP 服务统一读写同一索引文件

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: brinicle is a disk-first HNSW retrieval engine for vector search, structured item search, hybrid search, and autoco
> L130: * Disk-first HNSW search
> L135: * Lexical, semantic, and hybrid item search through one HNSW index

## 星数曲线

```mermaid
xychart-beta
    title "bicardinal/brinicle 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-29", "2026-12-28"]
    y-axis "stars" 100 --> 104
    line [101, 102, 103, 103]
```

2026-11-21 101 → 2026-12-28 103（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2ad6dd76f860` · [字段定义](../../DATASET.md)*
