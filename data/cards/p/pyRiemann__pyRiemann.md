# pyRiemann/pyRiemann

⭐ 791 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/pyRiemann/pyRiemann) · [官网](https://pyriemann.readthedocs.io) · 组织维护

**基于黎曼几何处理多元数据的 scikit-learn 风格 Python 机器学习库**

基于 scikit-learn API 的 Python 机器学习包，通过对称正定（SPD）/Hermitian 正定（HPD）矩阵的黎曼几何处理与分类实值/复值多元数据。围绕生物电信号（EEG/MEG/EMG）设计，用于脑机接口中的运动想象、ERP、SSVEP 范式分类，支持基于扩展标签的跨会话/跨被试迁移学习；也适用于遥感雷达图像的协方差估计。核心函数经 Python Array API 透明支持 NumPy 与 PyTorch 后端，PyTorch 张量传入时可启用 GPU 加速与自动微分；SPD Learn 在此之上用 PyTorch 构建黎曼神经网络（SPDNet、TSMNet 等）。通过 PyPI、conda-forge 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scikit-learn 兼容 API，可直接接入 sklearn 交叉验证与 pipeline
- 支持运动想象、ERP、SSVEP 等 BCI 范式与多源迁移学习
- NumPy/PyTorch 双后端，可选 GPU 加速与 autograd
- 覆盖高光谱与 SAR 图像的协方差矩阵处理

## 适用场景

- 对 EEG 信号做黎曼几何分类构建脑机接口
- 跨会话或跨被试的 BCI 迁移学习实验
- 雷达/高光谱图像的滑窗协方差估计与处理
- 在 sklearn pipeline 中组合协方差估计与分类器

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: pyRiemann is a Python machine learning package based on scikit-learn API.
> L26: and classifying them using the Riemannian geometry of SPD matrices [[1]](#1).
> L39: pyRiemann's core utility functions support both NumPy and PyTorch backends

## 星数曲线

```mermaid
xychart-beta
    title "pyRiemann/pyRiemann 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 785 --> 792
    line [786, 788, 786, 787, 788, 789, 791, 791]
```

2026-12-03 786 → 2027-01-02 791（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fe1d36470db2` · [字段定义](../../DATASET.md)*
