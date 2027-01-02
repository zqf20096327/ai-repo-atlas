# NVIDIA/model-distillation-finetuning-recipes

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NVIDIA/model-distillation-finetuning-recipes) · 组织维护

**LoRA 微调与知识蒸馏的 PyTorch 参考配方，面向 GPU 训练者**

NVIDIA 提供的研究型训练代码库：以紧凑的显式训练循环实现 LoRA 监督微调、基于 logit 的教师-学生 KL 蒸馏，以及决策模型微调，使用 Hugging Face 模型、PEFT 适配器与 FSDP2 分布式（torchrun 单/多节点）。支持 Qwen3 与 NemotronH 架构，其他架构需显式适配；仅含训练配方，不提供部署保证或预训练权重，要求 NVIDIA GPU，推荐使用配套 NGC PyTorch/CUDA 容器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LoRA 微调、KL 蒸馏与决策模型微调三类配方脚本
- FSDP2 分布式，torchrun 单/多节点直接启动
- assistant-only loss 掩码（Jinja 聊天模板）与混合推理损失权重
- 提供数据加载校验脚本与确定性测试套件

## 适用场景

- 在 NVIDIA GPU 上对 Qwen3/NemotronH 模型做 LoRA 微调
- 用教师-学生 KL 蒸馏训练小模型
- 微调自定义决策模型并评估打分
- 搭建可复现的分布式训练实验环境

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Reference PyTorch recipes for LoRA supervised fine-tuning, logit-based
> L5: intentionally compact: Hugging Face models, PEFT adapters, `torch.distributed`,
> L8: This is research software. It requires NVIDIA GPUs for training and does not
> L21: - Direct single-node and multi-node `torchrun` launch paths.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/model-distillation-finetuning-recipes 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 23
    line [13, 14, 16, 17, 18, 20, 21, 22, 22]
```

2026-12-18 13 → 2027-01-02 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `28d6ad22eccc` · [字段定义](../../DATASET.md)*
