# gburd/pg_turbovec

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/gburd/pg_turbovec) · 个人维护

**Postgres 向量相似检索扩展：量化压缩存储与近邻搜索**

基于 Google Research TurboQuant 算法的 PostgreSQL 扩展（Rust/pgrx 构建），在表内存储量化向量索引，支持 1-bit sign-BQ 加全精度重排、2/3/4-bit TurboQuant，提供 flat 量化扫描、可选 IVF（out-of-core 支持大于内存的索引）等三种索引类型，覆盖 L2/内积/余弦/L1 距离算子、过滤检索、ColBERT 式 MaxSim 重排与 RRF 融合，函数名与 pgvector 兼容。面向在 Postgres 内做向量检索的开发者；README 明确列出平局与劣势场景（高并发吞吐、千万级 ANN 延迟），v2.0 存在线格式不兼容升级需 REINDEX，Vamana 图索引已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1-bit + 全精度重排与 2/3/4-bit TurboQuant 量化索引
- IVF 层 out-of-core 端到端，可构建与查询超过内存的索引
- pgvector 兼容函数名，支持任意 Postgres 客户端语言
- 过滤检索支持 partial index、in-kernel allowlist 与 iterative scan

## 适用场景

- 在 Postgres 中以更小磁盘占用存储 embedding 索引并做相似检索
- 语料大于内存时用 IVF 构建与查询向量索引
- 需要精确召回（R@10=1.0）的向量检索场景
- 在 Postgres 内做混合检索（MaxSim 重排、RRF 融合）

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Open-source vector similarity search for PostgreSQL, backed by Google
> L7: Store compact vector indexes alongside your PostgreSQL data: **1-bit sign-BQ
> L41: PostgreSQL 13-19

## 星数曲线

```mermaid
xychart-beta
    title "gburd/pg_turbovec 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6e8bd0cde91b` · [字段定义](../../DATASET.md)*
