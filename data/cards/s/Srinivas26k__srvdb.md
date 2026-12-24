# Srinivas26k/srvdb

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Srinivas26k/srvdb) · [官网](https://srinivas26k.github.io/srvdb/) · 个人维护

**给本地 AI 应用用的嵌入式向量数据库（Python/Rust）**

以库形式嵌入进程运行的向量数据库：数据存于本地磁盘，无服务进程、无 Docker、无网络访问，用于本地 RAG、语义搜索与 AI agent 记忆。Rust 实现，提供 Python 与 Rust 两套 API；支持 Flat/HNSW/IVF/SQ8/PQ/RaBitQ 六种索引、过滤搜索、BM25 关键词搜索与混合排序。通过校验和文件、原子保存与崩溃测试实现持久化保证。Python 侧从 PyPI 安装预编译 wheel；从源码构建需 Rust 1.99+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种向量索引（Flat/HNSW/IVF/SQ8/PQ/RaBitQ）可按名称与参数选择
- BM25 关键词搜索与 Reciprocal Rank Fusion 混合搜索
- 校验和+原子保存的崩溃安全保证，崩溃后恢复到最近一次 save() 的状态
- 内存预算模式随数据增长自动重编码为更低位宽

## 适用场景

- 在本地离线环境为文档做语义搜索与 RAG
- 为 AI agent 存储和检索长期记忆
- 在边缘/无服务器场景存储和查询 embeddings

## 场景标签

`向量数据库` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: SrvDB (spelled S-R-V-D-B) is a library, not a service: it stores embeddings
> L24: network access. Use it for local RAG, semantic search and AI agent memory.
> L55: |HNSW|Graph index, approximate, true cosine scores (default index)|HNSW|

## 星数曲线

```mermaid
xychart-beta
    title "Srinivas26k/srvdb 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-06", "2026-12-24"]
    y-axis "stars" 15 --> 20
    line [16, 18, 19, 19]
```

2026-11-25 16 → 2026-12-24 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1e3023da17d4` · [字段定义](../../DATASET.md)*
