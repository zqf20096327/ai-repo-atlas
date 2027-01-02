# nkarasiak/dzetsaka

⭐ 100 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/nkarasiak/dzetsaka) · 个人维护

**QGIS 遥感影像分类插件：11 种机器学习算法做栅格分类**

面向 QGIS 用户的栅格分类插件：输入一张栅格与一个 ROI 矢量图层（shapefile/GeoPackage 等）即可训练并生成分类图。基于 Mathieu Fauvel 的 GMM 分类器发展而来，现内置 11 种机器学习算法（RF、SVM、KNN、XGBoost、CatBoost 等），支持交叉验证网格搜索与 Optuna 超参数调优、SHAP 解释和类别不平衡处理（SMOTE）。依赖缺失时插件可自动后台运行 pip 安装；ML 代码独立于 QGIS 运行，提供 CLI 用于批处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种机器学习算法，含 XGBoost/CatBoost 可选后端
- 交叉验证网格搜索与 Optuna 超参数调优
- SHAP 解释与 SMOTE 类别不平衡处理
- 依赖缺失自动 pip 安装，并提供独立 CLI（classify/train）

## 适用场景

- 对卫星影像做土地覆盖/植被分类
- 在 QGIS 中用 ROI 样本训练分类模型并复用到其他影像
- 用 CLI 对栅格批量分类并输出置信度图

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: dzetsaka dzetsaka logo is a raster classification plugin for QGIS. It started around the Gaussian Mixture Model clas
> L30: - Support Vector Machine (SVM)

## 星数曲线

```mermaid
xychart-beta
    title "nkarasiak/dzetsaka 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-12-04 99 → 2027-01-02 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5adfe7e8dda1` · [字段定义](../../DATASET.md)*
