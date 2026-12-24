# mdabros/XGBoostSharp

⭐ 23 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mdabros/XGBoostSharp) · 个人维护

**XGBoost 的 .NET 包装库，在 C# 中提供 Python 风格 API**

基于 XGBoost Python API 封装的 .NET 库，目标是让 C# 开发者获得与 Python API 相似的使用体验。当前支持 XGBoostClassifier（分类）与 XGBoostRegressor（回归），提供 Fit/Predict 训练预测接口、CrossValidate 交叉验证（输出每轮训练与验证指标均值和标准差）以及 DMatrix 数据结构（可从二维 float 数组构建）。安装通过 nuget.org 提供托管包，附带 CPU（win-x64/linux-x64/osx-x64/osx-arm64）与 CUDA 12.8 Windows 原生包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 XGBoostClassifier 与 XGBoostRegressor 两种模型封装
- CrossValidate 交叉验证输出每轮训练/验证指标均值与标准差
- DMatrix 数据结构支持从二维 float 数组构建
- 通过 nuget.org 提供含 CPU/CUDA 原生库的托管包

## 适用场景

- 在 C#/.NET 项目中训练和使用梯度提升分类模型
- 在 .NET 中做回归预测并查看每轮 boosting 指标
- 复用 XGBoost 经验而无需编写 Python 代码

## 场景标签

 · 领域:机器学习/通用 ML 库

## 证据(README 行号)

> L7: .Net wrapper for XGBoost based on the Python API.
> L10: Currently supports `XGBoostClassifier` and `XGBoostRegressor`.

## 星数曲线

```mermaid
xychart-beta
    title "mdabros/XGBoostSharp 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a81bae56daf7` · [字段定义](../../DATASET.md)*
