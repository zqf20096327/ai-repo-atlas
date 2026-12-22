# DJC-GO-SOLO/Latent-SFT

⭐ 62 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/DJC-GO-SOLO/Latent-SFT) · 个人维护

**Latent-SFT 论文官方实现：词表空间潜链推理训练流程**

提供 Latent-SFT 两阶段框架的完整训练管线：第一阶段用 encoder-decoder 将显式 CoT 轨迹压缩为词表空间的 top-k 叠加潜链（分 encoder、decoder、联合三步训练），随后生成潜标签软标签并合并 LoRA 权重；第二阶段以 CE+KL 目标训练模型自主生成潜链，支持 Gumbel-Softmax 扰动。附 GSM8k/Math500 等任务配置与 Hugging Face 数据下载说明。面向复现论文或研究潜推理方法的研究者，需 Python 3.12、PyTorch 与 DeepSpeed 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段训练管线：潜链蒸馏 + 自主潜推理训练（CE+KL 损失）
- top-k 词表叠加表示潜 token，默认与 Latent-GRPO 兼容
- 提供 compression_rate 与 topk_interpolation 等关键参数说明
- 配套 Hugging Face 数据集与 GSM8k/Math500 任务脚本

## 适用场景

- 复现 Latent-SFT 论文的数学推理实验
- 研究词表空间潜推理与 CoT 压缩方法
- 在自己数据上蒸馏压缩推理链做 SFT

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10:  Official implementation of Latent-SFT, a two-stage framework for teaching LLMs to reason in vocabulary-space laten
> L29: - **Latent-Vocab**: Constrains latent states to the vocabulary embedding space through top-k lexical superposition.
> L106: Latent-SFT follows the paper's two-stage procedure:

## 星数曲线

```mermaid
xychart-beta
    title "DJC-GO-SOLO/Latent-SFT 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-23 62 → 2026-12-22 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4038763fa78c` · [字段定义](../../DATASET.md)*
