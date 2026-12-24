# arcee-ai/DALM

⭐ 345 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/arcee-ai/DALM) · [官网](https://www.arcee.ai) · 组织维护

**领域适配语言模型工具包：端到端 RAG 训练与评测**

由 Arcee 团队开源的 DALM 工具包，用于微调完全可微的端到端 RAG（RAG-end2end）架构。核心机制：将原 RAG-end2end 方法改造为支持 Llama、Falcon、GPT 等 decoder-only 模型，并引入 in-batch negative 与边缘化结合以提升训练效率。功能覆盖检索器对比学习训练、检索器与生成器联合训练、基于 HNSW 向量检索的评测（recall/hit rate），以及数据预处理与合成问答数据生成。可通过 pip 安装或源码开发安装，提供 dalm CLI。参考实验配置为单张 A100 80GB 训练 7 小时。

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

- 支持 decoder-only 模型（Llama/Falcon/GPT）的 RAG-end2end 联合训练
- 检索器对比学习训练与检索器-生成器联合训练两条路径
- 基于 HNSW 的最近邻检索评测，输出 recall 与 hit rate
- 含数据预处理与合成 QA 数据生成（dalm qa-gen）

## 适用场景

- 用自有领域语料微调检索器与生成器，构建端到端 RAG 系统
- 对比学习训练领域专属检索器并评测召回效果
- 为缺少标注的数据集批量生成问答对用于训练

## 场景标签

`RAG` `微调` `模型评测` `向量数据库` · 领域:评测与运维

## 证据(README 行号)

> L17: This repository primarily contains code for fine-tuning a **fully differential** Retrieval Augmented Generation (RA
> L23: - Inside the training folder, you'll find two codes to train the RAG-end2end and Retriever with contrastive learnin
> L25: - All evaluations related to the Retriever and the Generator are located in the eval folder.

## 星数曲线

```mermaid
xychart-beta
    title "arcee-ai/DALM 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 344 --> 346
    line [345, 345]
```

2026-12-23 345 → 2026-12-24 345（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c107d8553df2` · [字段定义](../../DATASET.md)*
