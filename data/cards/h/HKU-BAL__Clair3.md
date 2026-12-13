# HKU-BAL/Clair3

⭐ 402 · Python · 推送 2026-12-11 · [GitHub](https://github.com/HKU-BAL/Clair3) · 组织维护 · 中文 README

**面向长读长测序的种系小变异深度学习检测工具**

Clair3 是针对长读长测序数据的种系小变异检测器，组合两种互补模型：pileup 调用快速处理多数候选变异，全比对调用从单倍型解析的全比对中解决不确定候选。支持 ONT 与 PacBio 数据，输出 VCF/gVCF，含内置预训练模型并可训练新模型。v2.0 后端迁移至 PyTorch，支持 NVIDIA CUDA 与 AMD ROCm GPU 加速，v1 的 TensorFlow 模型与 v2 不兼容。安装途径包括 bioconda 与 Docker，另提供面向 agentic AI 编码助手的 Clair-skills 插件。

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

- pileup 与全比对双模型组合的变异调用流程
- 支持 ONT（含 Dorado move-table 信号感知模型）与 PacBio HiFi 等多种预训练模型
- GPU 支持 NVIDIA CUDA 与 AMD Instinct ROCm，并兼容 Apple Silicon
- 支持 BAM/CRAM 输入与训练新模型

## 适用场景

- 对 ONT 纳米孔测序数据做种系 SNP/indel 变异检测
- 对 PacBio HiFi 数据调用小变异
- 用自己的测序数据训练定制化变异调用模型
- 利用 GPU 加速大规模样本的变异检测流程

## 场景标签

 · 领域:生物信息学/基因组学

## 证据(README 行号)

> L19: **Clair3** is a germline small-variant caller for long-read sequencing. It combines two complementary models to bal
> L87: - **PyTorch migration.** The deep-learning backend moved from TensorFlow to PyTorch. **v1 TensorFlow models are _no
> L7:  Symphonizing pileup and full-alignment for deep-learning-based long-read variant calling

## 星数曲线

```mermaid
xychart-beta
    title "HKU-BAL/Clair3 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-27", "2026-12-13"]
    y-axis "stars" 398 --> 403
    line [399, 401, 402, 402]
```

2026-11-14 399 → 2026-12-13 402（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `91da7d952492` · [字段定义](../../DATASET.md)*
