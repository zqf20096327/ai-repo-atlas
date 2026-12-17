# HKU-BAL/Clair3

⭐ 402 · Python · 推送 2026-12-13 · [GitHub](https://github.com/HKU-BAL/Clair3) · 组织维护

**面向长读长测序的深度学习胚系小变异检测工具**

Clair3 是用于长读长测序数据的胚系小变异检测器，结合 pileup 快速调用与全比对调用两个互补模型，前者处理大部分候选变异，后者解决不确定候选。支持 ONT 与 PacBio 数据，v2.0 起后端迁移至 PyTorch，新增 ONT 信号感知模型，输出 VCF/gVCF。通过 bioconda、Docker（含 GPU 镜像）安装，GPU 版本需 NVIDIA CUDA 或 AMD ROCm 环境，提供预训练模型打包与转换脚本。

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

- pileup 与全比对双模型结合的变异检测流程
- 支持 ONT 信号感知模型与 PacBio Revio 模型
- 提供 Linux NVIDIA CUDA/AMD ROCm 与 Apple Silicon GPU 支持
- bioconda 与 Docker（含 GPU/ROCm 镜像）分发

## 适用场景

- ONT 纳米孔测序数据的胚系 SNP/indel 检测
- PacBio HiFi 数据的变异检测与 gVCF 输出
- 需要基因分型相位信息的群体基因组学分析

## 场景标签

 · 领域:生物信息学/基因组学

## 证据(README 行号)

> L19: **Clair3** is a germline small-variant caller for long-read sequencing. It combines two complementary models to bal
> L87: - **PyTorch migration.** The deep-learning backend moved from TensorFlow to PyTorch. **v1 TensorFlow models are _no
> L94: Native GPU support on Linux (NVIDIA CUDA and AMD Instinct ROCm) and Apple Silicon. Clair3 on GPU runs **~5× faster 

## 星数曲线

```mermaid
xychart-beta
    title "HKU-BAL/Clair3 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-27", "2026-12-17"]
    y-axis "stars" 398 --> 403
    line [399, 401, 402, 402]
```

2026-11-18 399 → 2026-12-17 402（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `c49cce5ba5cf` · [字段定义](../../DATASET.md)*
