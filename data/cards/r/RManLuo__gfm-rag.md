# RManLuo/gfm-rag

⭐ 315 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/RManLuo/gfm-rag) · [官网](https://rmanluo.github.io/gfm-rag/) · 组织维护 · 中文 README

**面向 RAG 的图基础模型检索器：从知识图谱检索相关文档**

GFM-RAG 是基于图神经网络的 RAG 检索流水线：先从文档构建图索引捕捉知识关系，再将查询与图索引导入预训练的图基础模型检索器，输出相关文档供 LLM 生成回答。检索器经大规模训练，可直接用于未见过的数据集而无需微调，也可在自有数据上微调以适配特定领域。以 Python 包形式发布，依赖 Python 3.12 与 CUDA 12+，支持多 GPU/多节点训练，已发布 8M 与 34M 两个预训练检查点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图基础模型检索器可直接泛化到未见数据集，无需微调
- 支持从原始文档自动建图，或直接载入 nodes/relations/edges 三文件格式的既有图
- 单步检索完成多跳推理，并可展示推理路径
- 支持多 GPU 与多节点微调训练，兼容任意 agent 框架做多步推理

## 适用场景

- 在自己的文档集上构建图索引并检索相关文档用于问答
- 已有知识图谱直接接入检索器做检索与推理
- 在特定领域数据上微调图检索模型提升检索效果

## 场景标签

`RAG` `知识图谱` `微调` · 领域:知识与检索

## 证据(README 行号)

> L21: The GFM-RAG is the first graph foundation model-powered RAG pipeline that combines the power of graph neural networ
> L23: We first build a graph-index from the documents to capture the relationships between knowledge. Then, we feed the q
> L49: - Python 3.12

## 星数曲线

```mermaid
xychart-beta
    title "RManLuo/gfm-rag 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-10", "2026-12-17"]
    y-axis "stars" 313 --> 316
    line [315, 314, 315, 315]
```

2026-11-18 315 → 2026-12-17 315（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `720da4ea4677` · [字段定义](../../DATASET.md)*
