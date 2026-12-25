# MinishLab/tokenlearn

⭐ 114 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MinishLab/tokenlearn) · [官网](https://minish.ai/packages/tokenlearn/usage) · 组织维护

**为 NLP 研究与工程预训练 Model2Vec 静态词嵌入的训练工具**

Tokenlearn 是 MinishLab 提供的静态嵌入模型训练方法与 Python 包，通过两步流程预训练 Model2Vec 静态嵌入模型：featurize 步骤用 sentence transformer 从 HuggingFace 数据集生成词元平均嵌入，train 步骤以这些嵌入为目标预训练静态模型。曾用于训练 Potion 系列模型（potion-base-32M 至 2M）及 potion-multilingual-128M。提供 CLI 命令、可选评估依赖与引用信息，训练假设 tokenizer 的 padding token ID 为 0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- featurize CLI 从任意 HuggingFace 数据集生成词元平均嵌入数据集
- train CLI 以特征化嵌入为目标预训练 Model2Vec 静态模型
- 训练输出基础模型与加权模型两个版本，加权版用于下游任务
- 提供可选评估依赖与 MTEB 类任务评估代码

## 适用场景

- 从自有语料预训练静态嵌入模型
- 复现 Potion 系列模型的训练流程
- 训练后将模型推送到 HuggingFace Hub 并做基准评估

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L16: Tokenlearn is a method to pre-train Model2Vec static embedding models. The original version, used to train the firs
> L26: Tokenlearn consists of two steps: **featurize** (create mean token embeddings from a sentence transformer) and **tr

## 星数曲线

```mermaid
xychart-beta
    title "MinishLab/tokenlearn 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-22", "2026-12-25"]
    y-axis "stars" 111 --> 115
    line [112, 113, 114, 114]
```

2026-11-26 112 → 2026-12-25 114（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6b474fe43657` · [字段定义](../../DATASET.md)*
