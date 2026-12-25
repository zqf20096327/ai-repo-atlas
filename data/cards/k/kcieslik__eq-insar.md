# kcieslik/eq-insar

⭐ 18 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/kcieslik/eq-insar) · 个人维护

**面向 ML 训练的合成 InSAR 形变数据生成 Python 库**

基于弹性半空间正演模型，从震源参数生成带标签的合成 InSAR 干涉图，供机器/深度学习训练使用。支持任意断层几何（走向/倾角/滑动角控制）、9 颗真实卫星参数（Sentinel-1、ALOS-2、NISAR 等）、缠绕/解缠相位、LOS 形变与分割掩码输出，默认含空间相关幂律大气噪声，所有调用接受 seed 保证可复现。核心计算仅依赖 NumPy，matplotlib/rasterio/netCDF4 为可选依赖；通过 PyPI 安装，提供教程与 U-Net 快速入门 notebook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次函数调用批量生成带标签干涉图训练数据
- 9 颗真实卫星波段/入射角参数内置
- 输出缠绕相位、解缠相位、LOS 形变与分割掩码
- seed 可复现，默认 Kolmogorov β=5/3 相关噪声

## 适用场景

- 为形变检测分割模型生成标注训练集
- 批量生成不同震级/断层几何的样本做实验
- 在 Colab 上训练 U-Net 分割模型

## 场景标签

 · 领域:地球物理/遥感数据生成

## 证据(README 行号)

> L3: **Generate synthetic earthquake InSAR data in minutes.**
> L34: - **ML training data on demand** — generate thousands of labelled interferograms with one function call
> L58: |earthquake_deformation_segmentation_unet.ipynb|**U-Net segmentation quickstart** — generate synthetic data, train,

## 星数曲线

```mermaid
xychart-beta
    title "kcieslik/eq-insar 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fcc2b44d4546` · [字段定义](../../DATASET.md)*
