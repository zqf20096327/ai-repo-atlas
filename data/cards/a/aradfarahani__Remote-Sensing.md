# aradfarahani/Remote-Sensing

⭐ 39 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/aradfarahani/Remote-Sensing) · [官网](https://FEZtool.com) · 个人维护

**Python 遥感学习项目：覆盖影像导入到 CNN 岩性分类的 15 个主题**

作者个人探索现代遥感技术的 Python 项目，受 ENVI 启发，按主题文件夹组织为 15 个模块：卫星影像导入与可视化、图像增强（Gamma/对数/Sigmoid）、shapefile 掩膜、正射镶嵌、HSV 分析、光谱剖面、PCA 降维、光谱指数计算、k-means 聚类、空间滤波、变化检测（CVA）、GLCM 纹理分析、SVM 分类、时间序列分析，以及基于 Sentinel-2 数据的 CNN 岩性分类（含 ROC 曲线与混淆矩阵验证）。数据源包括 Landsat-8 与 Sentinel-2 影像，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个主题文件夹覆盖遥感处理完整流程（导入→增强→分类）
- CNN 岩性分类使用 Sentinel-2 数据并以 ROC 与混淆矩阵验证
- 使用 scikit-image/scikit-learn 实现 PCA、聚类与 SVM 分类
- 支持 Landsat-8 与 Sentinel-2 卫星影像处理

## 适用场景

- 学习用 Python 处理和可视化卫星影像
- 对遥感影像做光谱指数、聚类与监督分类
- 基于多时相影像做变化检测分析

## 场景标签

`教程课程` `图像视频处理` · 领域:学习与行业

## 证据(README 行号)

> L4: "Remote Sensing" is a Python-based project inspired by ENVI (developed by L3Harris Geospatial) but designed to push 
> L70: ### 15. Convolutional Neural Network (CNN)

## 星数曲线

```mermaid
xychart-beta
    title "aradfarahani/Remote-Sensing 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-26 39 → 2026-12-25 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c4b0ffae026e` · [字段定义](../../DATASET.md)*
