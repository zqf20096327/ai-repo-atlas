# roksolana-shendiukh/statistics-textbook-rag

⭐ 3 · Python · 推送 2026-11-29 · [GitHub](https://github.com/roksolana-shendiukh/statistics-textbook-rag) · 个人维护

**面向开发者的教科书问答 RAG 系统：带页码引用与拒答机制**

基于 OpenStax《Introductory Statistics 2e》第 2-3 章（162 页）构建的检索增强生成系统，仅从书本内容作答并为每条陈述标注页码，答案不在文档中时拒答。索引阶段逐页提取 PDF 文本并按 128 token 分块，用 all-MiniLM-L6-v2 嵌入；回答阶段采用 dense + BM25 混合检索，经 RRF 融合取 top-6，余弦相似度低于 0.55 时不调用 LLM 直接拒答；生成使用 Databricks 上的 Llama 3.3 70B。附 15 题人工标注集的检索与答案评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：dense + BM25 经 RRF 融合（Hit@5=0.92，MRR=0.63）
- 余弦相似度阈值 0.55 拒答门控，不调用 LLM 即返回未收录
- 每个答案附页码引用 [p. N]，仅依据上下文生成
- 附 15 题人工标注评测集与分块重叠实验

## 适用场景

- 对单一文档构建带出处引用的问答系统
- 参照其混合检索与阈值拒答方案设计 RAG 流水线
- 复用其分块重叠与检索方法的对比评测思路

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Retrieval-Augmented Generation system that answers questions about Introductory Statistics 2e (OpenStax, CC BY 4.0
> L42: 5. **Generation:** Llama 3.3 70B (temperature 0) answers **only** from the context and cites `[p. N]`.

## 星数曲线

```mermaid
xychart-beta
    title "roksolana-shendiukh/statistics-textbook-rag 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `bc76afe10872` · [字段定义](../../DATASET.md)*
