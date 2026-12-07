# HKU-BAL/Clair3

⭐ 402 · Python · 推送 2026-12-06 · [GitHub](https://github.com/HKU-BAL/Clair3) · 组织维护 · 中文 README

**面向科研的长读长测序种系小变异检测工具**

Clair3 是针对长读长测序（ONT/PacBio）的种系小变异调用器，采用 pileup 与 full-alignment 两个互补模型：pileup 快速处理多数候选位点，full-alignment 处理不确定候选。基于深度学习，v2.0 已迁移到 PyTorch，提供 ONT 与 PacBio 多种预训练模型，输出 VCF/gVCF，支持性染色体倍性（--gender）、信号感知（move-table）模型调用。通过 bioconda、Docker 安装，支持 Linux GPU（CUDA/ROCm）与 Apple Silicon，并有配套 Agent Skill 插件供 Claude Code、Cursor 等 AI 编码助手选用工具与生成命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pileup 与 full-alignment 双模型组合的变异调用
- 支持 ONT move-table 信号感知模型与 PacBio Revio 模型
- 提供预构建 GPU Docker 镜像（CUDA 与 AMD ROCm）
- 输出 VCF/gVCF，支持 CRAM 3.1 输入

## 适用场景

- 对 ONT/PacBio 长读长测序数据做种系小变异检测
- 用 GPU 加速大规模样本的变异调用流程
- 为肿瘤/正常配对样本等场景选择 Clair 套件中的其他工具
- 训练自定义变异调用模型（提供训练张量生成流程）

## 场景标签

 · 领域:生命科学/基因组学

## 证据(README 行号)

> L19: **Clair3** is a germline small-variant caller for long-read sequencing. It combines two complementary models to bal
> L22: - **Full-alignment calling** — computationally intensive, resolves uncertain candidates from haplotype-resolved ful
> L7:  Symphonizing pileup and full-alignment for deep-learning-based long-read variant calling

## 星数曲线

```mermaid
xychart-beta
    title "HKU-BAL/Clair3 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 393 --> 403
    line [394, 397, 398, 399, 401, 402, 402]
```

2026-11-07 394 → 2026-12-07 402（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3b5c50cf90c6` · [字段定义](../../DATASET.md)*
