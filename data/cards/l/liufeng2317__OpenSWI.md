# liufeng2317/OpenSWI

⭐ 20 · Jupyter Notebook · CC-BY-4.0 · 推送 2026-12-24 · [GitHub](https://github.com/liufeng2317/OpenSWI) · [官网](https://liufeng2317.github.io/OpenSWI/) · 组织维护

**面波频散曲线反演的基准数据集与建模工具链**

OpenSWI 是面向面波频散曲线反演的基准数据集项目，包含三个数据集：OpenSWI-shallow（源自 OpenFWI 的约 2200 万条 1-D 速度剖面及频散曲线）、OpenSWI-deep（14 个全球与区域 3-D 地质模型生成的约 126 万条数据对）、OpenSWI-real（实测频散曲线与参考模型）。配套 SWIDP 流水线用于构建同类数据集：地质模型标准化、1-D 速度模型构建、扰动与生成式数据增广、基于优化 Disba 求解器的正演计算。项目另提供基于 CNN+Transformer 的端到端反演模型 DispFormer 及训练示例。数据托管于 Hugging Face，提供示例 notebook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个数据集：shallow 约 2200 万、deep 约 126 万数据对、real 实测基准
- SWIDP 模块化数据集构建流水线（含基于 Disba 的并行正演）
- v2.0 提供 Rayleigh/Love 模式 0-3 的相速度与群速度标签
- 提供 CNN+Transformer 端到端反演网络 DispFormer 与训练示例

## 适用场景

- 训练和评估面波频散曲线反演的深度学习模型
- 构建大规模面波频散数据集
- 评估反演模型对实测数据的泛化能力

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L13: >> **Abstract:** Surface wave dispersion curve inversion plays a critical role in both shallow resource exploration
> L242: This method leverages deep learning to directly invert surface wave dispersion curves (including period, phase vel

## 星数曲线

```mermaid
xychart-beta
    title "liufeng2317/OpenSWI 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-10-18 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `af6b7e646858` · [字段定义](../../DATASET.md)*
