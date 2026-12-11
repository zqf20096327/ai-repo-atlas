# arminkhayyer/pg_maxsim

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/arminkhayyer/pg_maxsim) · [官网](https://pgxn.org/dist/pg_maxsim/) · 个人维护

**PostgreSQL 的多向量 MaxSim 扩展：为 pgvector 补充 late-interaction 检索评分**

纯 C（PGXS）编写的零依赖 PostgreSQL 扩展，作为 pgvector 的配套组件：复用 pgvector 的 HNSW 索引做第一阶段召回，新增紧凑打包的多向量存储、SIMD 加速的 late-interaction（MaxSim）评分、1-bit Hamming 过滤、加权噪声底线打分、argmax 证据定位函数，以及无状态 MUVERA FDE 编码。支持 ColBERTv2、Jina-ColBERT-v2、ColPali、ColQwen、OmniEVIE-4B 等模型的向量，README 附带 BEIR SciFact 基准与 SIMD/量化/扩展性实验数据。需要 PostgreSQL 15–19 与 pgvector。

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

- SIMD 加速（AVX2+FMA/POPCNT、NEON）的 MaxSim 评分，运行时按 CPU 自动选择内核
- int8 与 1-bit Hamming 量化存储，提供精确文本序列化支持 pg_dump/逻辑复制
- maxsim_localize() 从 SQL 返回 argmax 证据定位（句子/字段/页面区域）
- 无状态 MUVERA FDE 编码提升第一阶段 HNSW 召回

## 适用场景

- 在 PostgreSQL 内对 ColBERT/ColPali 多向量做两阶段 RAG 检索与重排
- 用 SQL 定位检索命中文档中的具体支持句子或页面区域
- 为多向量检索扩展存储与索引构建成本

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **SIMD-accelerated multi-vector late-interaction (MaxSim), 1-bit Hamming filtering, weighted spherical noise-floor s
> L9: `pg_maxsim` is a zero-dependency, pure-C (PGXS) companion to `pgvector`. It reuses `pgvector`'s battle-tested HNSW i

## 星数曲线

```mermaid
xychart-beta
    title "arminkhayyer/pg_maxsim 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9da099ccd623` · [字段定义](../../DATASET.md)*
