# NEUIR/ExpandR

⭐ 39 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NEUIR/ExpandR) · [官网](https://passionate11.github.io/ExpandR-project-page/) · 组织维护 · 中文 README

**面向 IR 研究者的 LLM 查询扩写+稠密检索联合训练框架**

EMNLP 2025 Oral 论文 ExpandR 的官方代码库：用 LLM（Llama-3-8B-Instruct + LoRA）生成伪文档扩写查询，通过 RRF 融合检索排序奖励与自奖励信号构造偏好对，以 DPO 对齐扩写模型，并对比学习微调 AnchorDR 稠密检索器；检索时按 `0.5*(L2(q)+L2(d_pseudo))` 融合向量。提供 30 秒无 GPU CPU 演示、Colab 一键复现、BEIR-14 评测与 Quora 边界审计脚本，以及 HuggingFace 上的检查点与训练数据。完整训练需多 GPU；LLM 环境与检索器环境因 transformers 版本不兼容需分开安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DPO + LoRA 对齐查询扩写模型，RRF 融合两类奖励信号
- 30 秒零下载 CPU 演示：FAISS 向量融合与论文表格核验
- 提供 BEIR-14 自动评测与 Quora 边界行为审计脚本
- 检查点与训练数据公开于 HuggingFace Collection

## 适用场景

- 复现论文中的 BEIR-14 零样本检索结果
- 在 BEIR 数据集上评测查询扩写对稠密检索的影响
- 基于公开数据集重跑 DPO 与检索器联合训练
- 教学场景演示查询扩写与向量融合流程

## 场景标签

`RAG` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L71: We introduce **ExpandR**, a joint optimization framework that enhances dense retrieval by aligning Large Language M
> L73: ExpandR prompts LLMs to generate query expansions (pseudo-documents) and uses them to guide both contrastive dense 

## 星数曲线

```mermaid
xychart-beta
    title "NEUIR/ExpandR 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-12-20 39 → 2026-12-23 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3e687c355c56` · [字段定义](../../DATASET.md)*
