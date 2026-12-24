# databio/geniml

⭐ 22 · Python · BSD-2-Clause · 推送 2026-12-22 · [GitHub](https://github.com/databio/geniml) · [官网](https://docs.bedbase.org/geniml/) · 组织维护

**给基因组区间数据构建机器学习模型的 Python 包**

Geniml 是用于对基因组区间数据（BED 文件）构建机器学习模型的 Python 包，同时提供其他区间数据分析的辅助函数。默认安装不含机器学习与重型处理库，按需通过可选依赖组启用：ml 组（torch/transformers/gensim）用于嵌入与 ML 模型，sc 组（scanpy/anndata）用于单细胞数据处理，search 组（qdrant-client/fastembed）用于向量检索，另含 scembed、geneformer 相关组合。文档托管于 docs.bedbase.org。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 BED 格式基因组区间数据构建机器学习模型
- 可选依赖组按需启用：ml（torch/transformers）、sc（scanpy）、search（qdrant/fastembed）
- 提供向量检索能力（qdrant-client、fastembed）
- 附开发与贡献指南，pytest 测试

## 适用场景

- 为基因组区间数据训练嵌入或机器学习模型
- 处理单细胞数据并做区间分析
- 对基因组区间做向量检索

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Geniml is a python package for building machine learning models of genomic interval data (BED files). It also includ
> L25: pip install geniml[ml]       # torch, transformers, gensim — for embeddings and ML models

## 星数曲线

```mermaid
xychart-beta
    title "databio/geniml 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b9b8c2ceb191` · [字段定义](../../DATASET.md)*
