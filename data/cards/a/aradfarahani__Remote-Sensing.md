# aradfarahani/Remote-Sensing

⭐ 39 · Jupyter Notebook · MIT · 推送 2026-12-18 · [GitHub](https://github.com/aradfarahani/Remote-Sensing) · [官网](https://FEZtool.com) · 个人维护

**Python 遥感图像处理与分析方法示例集：覆盖导入到 CNN 分类**

受 ENVI 启发的 Python 遥感学习型项目，按 15 个主题文件夹组织：卫星影像导入与可视化、图像增强（Gamma/Log/Sigmoid）、shapefile 掩膜、正射镶嵌、HSV 分析、光谱剖面、PCA、光谱指数（植被/水）、k-means 聚类、空间滤波、CVA 变化检测、GLCM 纹理、SVM 分类、时间序列，以及基于 Sentinel-2 的岩性 CNN 分类（含 ROC 与混淆矩阵验证）。主要在 Landsat-8 影像上演示，MIT 许可。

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

- 15 个主题文件夹覆盖遥感处理全流程
- 基于 Landsat-8 与 Sentinel-2 影像的示例
- 含 PCA、k-means、SVM、CNN 等机器学习方法应用
- CNN 岩性分类附 ROC 曲线与混淆矩阵验证

## 适用场景

- 学习用 Python 导入与可视化卫星影像
- 对遥感影像做增强、掩膜与镶嵌处理
- 计算植被/水体光谱指数并做变化检测
- 参考 CNN/SVM 遥感分类工作流

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4: "Remote Sensing" is a Python-based project inspired by ENVI (developed by L3Harris Geospatial) but designed to push 
> L70: ### 15. Convolutional Neural Network (CNN)
> L71: Use CNNs for lithology classification on Sentinel-2 data, validated with ROC curves and confusion matrices:

## 星数曲线

```mermaid
xychart-beta
    title "aradfarahani/Remote-Sensing 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-20 39 → 2026-12-19 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a9921737ce6b` · [字段定义](../../DATASET.md)*
