# haimengzhao/quantum-oracle-sketching

⭐ 117 · Lean · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/haimengzhao/quantum-oracle-sketching) · 个人维护

**量子预言机草拟论文的代码仓库与教程基准**

论文《Exponential quantum advantage in processing massive classical data》的配套代码库：提供基于 JAX 的量子预言机草拟（QOS）两种模拟实现、QSVT 的 JAX 实现、合成基准套件，以及在 IMDb、20 Newsgroups、PBMC68k、Dorothea 四个真实数据集上的分类与降维实验脚本；另附交互式教程 Notebook 与 Lean 形式化说明。面向复现论文结果或学习 QOS 的量子机器学习研究者，实验依赖 Python/JAX 环境，GPU 为可选。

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

- JAX 实现的量子预言机草拟两种模拟模式（随机采样与期望幺正）
- QSVT 的 JAX 实现，含振幅放大、反演、阈值等
- 真实数据集实验管线（SVM/PCA），支持 bucket、稀疏 JL 等多种草拟模式
- 带 Lean 形式化：六个固定重复上限下的量子—经典分离定理

## 适用场景

- 复现论文中的量子机器学习基准图
- 通过 Notebook 学习 QOS 基本原语
- 在经典数据集上运行量子机器规模对照实验

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Code repository for our paper "Exponential quantum advantage in processing massive classical data".
> L10: - Core implementations of **quantum oracle sketching** in JAX.
> L14: - Real-dataset experiments (classification and dimension reduction) for demonstrating the exponential memory advant

## 星数曲线

```mermaid
xychart-beta
    title "haimengzhao/quantum-oracle-sketching 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 115 --> 118
    line [116, 117, 117]
```

2026-11-13 116 → 2026-12-12 117（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c762ba8a44e2` · [字段定义](../../DATASET.md)*
