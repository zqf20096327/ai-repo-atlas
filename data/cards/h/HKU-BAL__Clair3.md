# HKU-BAL/Clair3

⭐ 402 · Python · 推送 2026-12-29 · [GitHub](https://github.com/HKU-BAL/Clair3) · 组织维护

**长读长测序的深度学习胚系变异检测工具**

Clair3 是面向长读长测序（ONT/PacBio）数据的胚系小变异识别器，结合两类互补模型：快速的 pileup calling 处理大部分候选变异，计算量较大的 full-alignment calling 处理不确定候选。v2.0 迁移到 PyTorch 后端（不兼容 v1 TensorFlow 模型），支持 ONT move-table 信号感知调用、gVCF 输出、单倍型分型（LongPhase/WhatsHap），提供 GPU 版本（NVIDIA CUDA 与 AMD ROCm）及 Apple Silicon 支持。可通过 bioconda 与 Docker 安装，维护者为香港大学团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pileup 与 full-alignment 双模型组合调用长读长变异
- v2.0 迁移 PyTorch，支持 ONT move-table 信号感知模型
- GPU 支持 NVIDIA CUDA、AMD ROCm 与 Apple Silicon
- 提供预训练模型并支持自定义训练

## 适用场景

- 对 ONT/PacBio 长读长测序数据做胚系 SNP/indel 变异检测
- 利用 GPU 加速大规模样本的变异调用流程
- 使用 Dorado v5.2 basecall 数据启用信号感知调用

## 场景标签

 · 领域:计算生物学/基因组学

## 证据(README 行号)

> L7:  Symphonizing pileup and full-alignment for deep-learning-based long-read variant calling
> L19: **Clair3** is a germline small-variant caller for long-read sequencing. It combines two complementary models to bal

## 星数曲线

```mermaid
xychart-beta
    title "HKU-BAL/Clair3 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 401 --> 403
    line [402, 402]
```

2026-12-02 402 → 2027-01-01 402（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `55f782316dbf` · [字段定义](../../DATASET.md)*
