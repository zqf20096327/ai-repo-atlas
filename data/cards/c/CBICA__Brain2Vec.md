# CBICA/Brain2Vec

⭐ 22 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/CBICA/Brain2Vec) · 组织维护

**给脑影像研究者用的 3D MRI 自监督基础模型实现**

Brain2Vec 论文的 PyTorch 实现：基于 74,425 例 T1 脑部 MRI 预训练的 3D foundation model，支持提取 768 维嵌入、自行预训练、微调 ViT 做疾病分类或脑龄回归，以及用嵌入训练 SVM/MLP 等下游模型。本地使用需先申请 HuggingFace 访问权限，并要求输入经过去颅骨和线性配准预处理；也提供 NiChart 云端路径，上传原始扫描即可获得结果，无需 GPU 和安装。预训练脚本支持 SLURM 集群并行。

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

- 74,425 例 T1w MRI 预训练的 3D 自监督 foundation model
- 提取 768 维嵌入并训练下游 SVM/MLP 模型的流水线
- ViT 微调与 attentive probing 支持疾病分类和脑龄回归
- SLURM 集群并行训练支持

## 适用场景

- 从 T1 脑部 MRI 提取嵌入用于疾病分类研究
- 用预训练权重做脑龄预测
- 在自己数据上复现或继续预训练基础模型

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # Brain2Vec: A Self-Supervised 3D Foundation Model for Structural Brain MRI
> L7: Code for the Brain2Vec paper, a 3D foundation model pre-trained on 74,425
> L97: You can use the Brain2Vec frozen encoder to produce 768-dimensional embeddings from T1 scans.

## 星数曲线

```mermaid
xychart-beta
    title "CBICA/Brain2Vec 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-26"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-27 20 → 2026-12-26 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7c0ebea8728c` · [字段定义](../../DATASET.md)*
