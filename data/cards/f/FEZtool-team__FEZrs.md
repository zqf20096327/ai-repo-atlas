# FEZtool-team/FEZrs

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/FEZtool-team/FEZrs) · [官网](https://feztool.com/) · 组织维护

**遥感多光谱图像处理与光谱分析 Python 库**

面向遥感领域的地理空间多光谱图像处理库，提供滤波（高斯/拉普拉斯/中值等）、对比度增强、边缘检测、TIFF 栅格数据读取、光谱分析与遥感指数计算（NDVI/NDWI/SAVI 等），并含 KMeans、SVM、GLCM、PCA 等机器学习相关计算模块。通过 pip/conda/mamba 安装，支持与 FastAPI 类 Python Web 应用集成，提供在线文档、教程与 Zenodo 引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 计算模块，覆盖滤波、光谱指数、Mosaic、时相处理等
- 含 KMeans/SVM/GLCM/PCA 等机器学习分析模块
- 支持地理空间 TIFF 栅格与 Landsat8/Geoeye 卫星影像
- 提供 pip/conda/mamba 三种安装方式与在线文档教程

## 适用场景

- 对多光谱卫星影像做 NDVI 等遥感指数计算
- 对栅格影像做滤波、边缘检测等预处理
- 用 KMeans/SVM 对遥感影像做分类聚类
- 把影像分析能力集成进 FastAPI Web 服务

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: FEZrs is a Python library developed by FEZtool for geospatial multispectral image processing and spectral analysis i
> L16: ✅ Tools for image classification, clustering, and feature extraction
> L91: - `SVMCalculator`

## 星数曲线

```mermaid
xychart-beta
    title "FEZtool-team/FEZrs 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-24 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `397be3400069` · [字段定义](../../DATASET.md)*
