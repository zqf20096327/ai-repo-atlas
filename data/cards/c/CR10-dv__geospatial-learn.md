# CR10-dv/geospatial-learn

⭐ 30 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/CR10-dv/geospatial-learn) · [官网](https://ciaran1981.github.io/geospatial-learn/docs/html/index.html) · 个人维护

**Python 地理空间处理与机器学习库，面向遥感研究者**

geospatial-learn 是一个 Python 库，用于将 scikit-learn、xgboost 与 keras 模型应用于地理空间数据，并包含部分栅格与矢量操作功能。提供 raster（栅格 I/O、掩膜、滤波）、shape（区划统计、GLCM 纹理、轮廓提取）、learning（基于 sklearn/xgboost/keras/t-pot 建模并应用于栅格、矢量与点云数据）、handyplots（分类报告、混淆矩阵绘图）与 utils 模块。依赖 Python 3 与 Anaconda，通过 conda/mamba 环境文件安装。README 声明该仓库已不再维护。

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

- 将 sklearn、xgboost、keras、t-pot 模型应用于栅格、矢量与点云数据
- raster 模块支持栅格 I/O、掩膜与滤波
- shape 模块提供区划统计、GLCM 纹理与线/多边形操作
- handyplots 提供分类报告与混淆矩阵绘图

## 适用场景

- 对遥感影像做特征提取后训练机器学习模型
- 从影像提取区划统计与纹理特征并写入矢量格式
- 生成分类结果报告与混淆矩阵可视化

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Geospatial-learn is a Python lib for using scikit-learn, xgb and keras models with geo-spatial data. Some raster an
> L18: - The 'learning' module is for applying creating ML models and applying them to raster, vector and point cloud data

## 星数曲线

```mermaid
xychart-beta
    title "CR10-dv/geospatial-learn 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-18 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dcfebae390da` · [字段定义](../../DATASET.md)*
