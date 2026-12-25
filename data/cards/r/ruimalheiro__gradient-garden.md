# ruimalheiro/gradient-garden

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ruimalheiro/gradient-garden) · 个人维护

**面向 ML 研究者的模型训练与评估一体化实验平台**

面向机器学习研究者的开源代码库，将模型设计、数据准备、训练与评估整合在同一代码库中。当前支持语言建模任务：预训练、SFT 与 DPO，内置自研模型 Tendril/TendrilMoE 及 Hugging Face 模型包装器。通过 YAML recipe 驱动 prepare_datasets.py/train.py 流程，支持梯度累积、DDP/FSDP2 分布式执行、BF16 精度与 checkpoint 断点续训；evaluate.py 输出交叉熵损失与困惑度等指标，generate.py 支持文本生成。可配置使用 Weights & Biases。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML recipe 统一驱动数据准备、训练、生成与评估流程
- 支持预训练、SFT、DPO 三阶段及 checkpoint 对比评估
- 单机多卡 DDP（torchrun）与多节点 FSDP2 分布式训练
- CPU 本地调试路径（fp32、关闭 FSDP 的 local recipe）

## 适用场景

- 研究新架构或不同训练目标对模型学习的影响
- 在可控实验中预训练并微调小型语言模型
- 对两个 checkpoint 做验证损失与困惑度对比
- 多 GPU/多节点分布式训练语言模型

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Gradient Garden is an open source project for machine learning research. It brings together model design, data prepa
> L5: The goal is to help researchers design and implement new models, test ideas through controlled experiments and under

## 星数曲线

```mermaid
xychart-beta
    title "ruimalheiro/gradient-garden 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-26 26 → 2026-12-25 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `285c90c187df` · [字段定义](../../DATASET.md)*
