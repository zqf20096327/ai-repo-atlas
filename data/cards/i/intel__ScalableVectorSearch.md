# intel/ScalableVectorSearch

⭐ 245 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/intel/ScalableVectorSearch) · [官网](https://intel.github.io/ScalableVectorSearch/) · 组织维护

**Intel 的向量相似度搜索性能库，供应用与框架开发者使用**

SVS 是面向向量相似度搜索的 C++ 性能库，提供 Python API；基于 LVQ 量化与优化的索引/搜索算法，支持十亿级高维向量的相似度检索，支持欧氏距离、内积、余弦相似度及 float32/float16/uint8/int8 编码，针对 Intel Xeon CPU（第 2 代起）做优化。注意仓库仅含开源部分，LVQ 与 Leanvec 压缩技术为闭源，仅通过共享库与 PyPI 包提供且仅支持 Intel 硬件；无 AVX-512 时性能会下降并给出警告。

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

- 支持十亿级高维向量相似度搜索（欧氏距离/内积/余弦）
- Python API 与 C++ 集成两种使用方式
- 针对 Intel Xeon（2-6 代）与 AVX-512 指令优化
- LVQ/Leanvec 压缩为闭源，经共享库与 PyPI 包提供

## 适用场景

- 为检索增强生成（RAG）系统提供向量检索层
- 在大规模向量数据上做内存占用较小的相似度搜索
- 将高性能向量搜索集成进 C++ 性能关键应用

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: **Scalable Vector Search (SVS)** is a performance library for vector similarity search.
> L13: This enables application and framework developers using similarity search to unleash its performance on Intel(R) Xe
> L15: SVS offers a fully-featured and yet simple Python API, compatible with most standard libraries.

## 星数曲线

```mermaid
xychart-beta
    title "intel/ScalableVectorSearch 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 241 --> 247
    line [242, 243, 245, 246, 245, 245]
```

2026-12-03 242 → 2027-01-02 245（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3b6463ef2541` · [字段定义](../../DATASET.md)*
