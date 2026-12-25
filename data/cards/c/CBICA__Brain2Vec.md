# CBICA/Brain2Vec

⭐ 22 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/CBICA/Brain2Vec) · 组织维护

**结构脑 MRI 自监督 3D 基础模型：提取嵌入与疾病/脑龄预测**

Brain2Vec 论文的 PyTorch 实现，模型在 74,425 例 T1 加权脑 MRI 上预训练。用户可本地提取 768 维嵌入、自行预训练、微调 ViT 做疾病分类或脑龄回归，并用嵌入训练 SVM/MLP 等下游模型。本地推理前须做去颅骨与线性配准两步预处理，且需先在 Hugging Face 申请访问权限；也提供 NiChart 云端路径，无需预处理、安装或 GPU。预训练使用 2 块 A100 GPU，代码支持 SLURM 集群并行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 74,425 例 T1w 脑 MRI 上预训练的自监督 3D 基础模型
- 冻结编码器生成 768 维嵌入供 SVM/MLP 等下游分类器使用
- 提供 ViT 微调、attentive probing 与脑龄预测（ViT-BA）流程
- SLURM 集群并行训练支持；NiChart 云端免 GPU/免安装路径

## 适用场景

- 为脑 MRI 提取嵌入并训练疾病分类模型
- 做脑龄回归研究
- 在预训练权重基础上微调 ViT 做下游任务

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L1: # Brain2Vec: A Self-Supervised 3D Foundation Model for Structural Brain MRI
> L6: Code for the Brain2Vec paper, a 3D foundation model pre-trained on 74,425
> L10: or perform downstream classification inference using our pre-trained disease

## 星数曲线

```mermaid
xychart-beta
    title "CBICA/Brain2Vec 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-25"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-26 20 → 2026-12-25 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1af51fd1bf99` · [字段定义](../../DATASET.md)*
