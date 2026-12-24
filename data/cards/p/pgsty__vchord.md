# pgsty/vchord

⭐ 37 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/pgsty/vchord) · [官网](https://vchord.pgsty.com/docs/vchord) · 组织维护 · 中文 README

**PostgreSQL 的磁盘友好向量相似度搜索扩展（pgvecto.rs 后继）**

以 PostgreSQL 扩展形式提供向量相似度搜索，支持 PostgreSQL 15–19，运行于 x86_64 与 aarch64。提供两种索引：vchordrq（IVF/RaBitQ，面向大数据集，带过滤、重排序、外部构建与召回评估）与 vchordg（图索引，面向低延迟查询）；支持 L2、内积、余弦、范围搜索与多向量 MaxSim 算子，提供 vector、halfvec 及 rabitq4/rabitq8 量化类型。依赖 pgvector 的 vector 扩展，需写入 shared_preload_libraries 并重启 PostgreSQL。可与 vchord_bm25 与 pg_tokenizer 组合实现混合检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vchordrq（IVF/RaBitQ）与 vchordg（图索引）两种索引路径
- L2/内积/余弦/范围搜索与多向量 MaxSim 算子
- halfvec 与 rabitq4/rabitq8 量化类型，利用 FP16/AVX-512 加速
- 可与 vchord_bm25 + pg_tokenizer 组成向量与全文混合搜索

## 适用场景

- 在现有 PostgreSQL 中为表添加向量列与 ANN 索引
- 按租户等条件过滤后再做向量近邻查询
- 向量与全文混合检索（搭配 bm25 与分词器扩展）

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: vchord 1.5.0 provides disk-friendly vector similarity search for PostgreSQL 15–19 on `x86_64` and `aarch64`. It req
> L17: - **`vchordrq`**: IVF/RaBitQ indexing for large datasets, with filtering, reranking, external builds, and recall ev
> L24: Combine with vchord_bm25 and pg_tokenizer for hybrid vector and full-text search.

## 星数曲线

```mermaid
xychart-beta
    title "pgsty/vchord 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 38
    line [19, 20, 21, 22, 23, 24, 26, 27, 28, 30, 32, 33, 34, 37]
```

2026-11-25 19 → 2026-12-24 37（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `84e7fc3de95d` · [字段定义](../../DATASET.md)*
