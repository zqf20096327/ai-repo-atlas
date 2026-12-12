# Anri-Lombard/sallm

⭐ 44 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/Anri-Lombard/sallm) · [官网](https://aclanthology.org/2026.lrec-1.109/) · 个人维护

**南非 11 种官方语言的 LLM 训练与评测框架**

为南非 11 种官方书面语言提供开放语料、预训练模型及训练/评测代码库，包含 LREC 2026 论文（MzansiText/MzansiLM）的复现代码。SALLM 框架在同一 65,536-token 词表语料上对五种约 125M 的 decoder 架构（Llama 风格 Transformer、Mamba-2、xLSTM、Gated DeltaNet、混合架构）做受控预训练、全参数微调与评测，支持 Hydra 配置组合、W&B 记录、SLURM 集群脚本与 lm-eval 任务包评测。预训练需 Linux + CUDA GPU，测试与小型评测可在 CPU 上运行。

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

- 五种 ~125M decoder 架构在同一语料上的受控对比训练
- 覆盖南非 11 种官方语言的 3.8B token 开放语料
- 提供预训练/微调/评测/SLURM 集群运行的完整流水线
- 冻结快照与 lockfile 支持精确复现论文结果

## 适用场景

- 为南非语言预训练或微调 125M 级 decoder 模型
- 在相同设置下对比 Transformer/Mamba/xLSTM/GDN 架构
- 复现 LREC 2026 论文的语料、模型与评测结果

## 场景标签

`模型评测` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L9: This repository contains the code behind **MzansiText and MzansiLM: An Open Corpus and Decoder-Only Language Model f
> L44: SALLM supports controlled pretraining, full fine-tuning, and evaluation across five decoder architectures sized to 

## 星数曲线

```mermaid
xychart-beta
    title "Anri-Lombard/sallm 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-12"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-11-22 43 → 2026-12-12 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `65f07ef36872` · [字段定义](../../DATASET.md)*
