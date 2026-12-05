# TheoreticalEcology/s-jSDM

⭐ 82 · R · GPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/TheoreticalEcology/s-jSDM) · [官网](https://cran.r-project.org/web/packages/sjSDM/index.html) · 组织维护

**面向生态学研究者的可扩展联合物种分布模型 R 包**

sjSDM 是一个用于估计联合物种分布模型（jSDM）的 R 包，jSDM 是一种对多物种响应于环境、空间及物种间条件相关性的 GLMM。核心目标是提升 jSDM 的计算速度与可扩展性：不像其他包采用潜变量近似，它通过数值模拟在似然中拟合完整协方差矩阵。自 1.1.0 起核心代码基于 libtorch 的 torch 实现于 R 中，不再需要 Python/conda/PyTorch 环境。通过 CRAN 分发，GPU 使用随 torch 安装自动决定，支持 device="gpu"/"mps"。方法发表于 Pichler & Hartig (2021)。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 torch (libtorch) 的 R 实现，无需 Python/conda/PyTorch 后端
- 似然中拟合完整协方差矩阵，数值近似经模拟实现
- 支持 GPU（CUDA）与 Apple silicon (MPS) 设备选择
- 提供随机效应、ANOVA 变差分解与集合群落内部结构分析

## 适用场景

- 拟合多物种群落的环境-空间-关联联合分布模型
- 利用观测物种对位点缺失物种做条件预测
- 对环境、空间与物种关联项做方差分解与集合群落过程分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: The sjSDM package is an R package for estimating joint species
> L36: Since version 1.1.0 the core code of sjSDM is implemented in R on top of
> L70: There is no separate CPU and GPU build any more: whether the GPU can be

## 星数曲线

```mermaid
xychart-beta
    title "TheoreticalEcology/s-jSDM 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-05"]
    y-axis "stars" 78 --> 83
    line [79, 80, 81, 82, 82]
```

2026-11-02 79 → 2026-12-05 82（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6f69e868169a` · [字段定义](../../DATASET.md)*
