# 1yefuwang1/vectorlite

⭐ 360 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/1yefuwang1/vectorlite) · [官网](https://1yefuwang1.github.io/vectorlite/) · 个人维护

**SQLite 可加载扩展：为任意语言提供 SQL 接口的进程内向量检索**

Vectorlite 是基于 hnswlib 的 SQLite 运行时加载扩展，通过虚拟表与 SQL 标量函数提供近似最近邻（ANN）向量检索，可在任何带 SQLite 驱动的语言中使用。支持 l2/cosine/ip 距离、HNSW 参数调优、rowid 元数据谓词下推过滤、索引保存/加载（含 hnswlib 索引文件）、向量 JSON 序列化；实验性提供 SQLite 存储的 DiskANN 索引。当前为 beta，存在不兼容变更；新版要求显式 save/load 持久化。官方发布覆盖 Linux x64、Windows x64、macOS Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 hnswlib 的 SQL 接口 ANN 检索，任何有 SQLite 驱动的语言可用
- 支持索引保存/加载，可加载 hnswlib 创建的索引文件
- 实验性 SQLite-backed DiskANN：事务性写入、显式维护任务、量化选项
- SIMD 加速的向量距离计算（Google Highway），支持 float32/float16/bfloat16 存储

## 适用场景

- 在已用 SQLite 的应用中直接加入向量相似度检索
- 为 RAG 等场景存储与查询 embedding
- 跨语言进程内向量检索，无需独立向量数据库服务

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: Vectorlite is a Runtime-loadable extension for SQLite that enables fast vector search based on hnswlib and works on 
> L31: 1. Fast ANN(approximate nearest neighbors) search backed by hnswlib. Vector query is significantly faster than simi
> L125: ### Virtual Table

## 星数曲线

```mermaid
xychart-beta
    title "1yefuwang1/vectorlite 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-10"]
    y-axis "stars" 359 --> 362
    line [360, 361, 360, 361, 360, 360]
```

2026-11-11 360 → 2026-12-10 360（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `646dcb733567` · [字段定义](../../DATASET.md)*
