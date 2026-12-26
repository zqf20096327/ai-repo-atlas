# mdabros/XGBoostSharp

⭐ 23 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mdabros/XGBoostSharp) · 个人维护

**为 .NET 开发者提供 XGBoost 的 C# 封装库**

基于 Python API 设计的 XGBoost .NET 包装器，目标是让 C# 开发者获得与 Python 版 XGBoost 类似的使用体验。目前提供 XGBoostClassifier 和 XGBoostRegressor 两个模型类，包含 Fit 训练、DMatrix 数据结构以及交叉验证接口（输出各 boosting 轮次的训练/验证指标均值与标准差）。安装采用 NuGet 分发：托管包 XGBoostSharp 需引用原生包，也可选用自带 win-x64/linux-x64/osx-x64/osx-arm64 CPU 原生库的 XGBoostSharp-cpu 包，或带 CUDA 13.3 支持的 Windows CUDA 包。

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

- 提供 XGBoostClassifier 与 XGBoostRegressor，API 对齐 Python 版
- CrossValidate 交叉验证输出每轮指标的均值与标准差
- NuGet 提供三种包：托管包、多平台 CPU 包、Windows CUDA 包
- 原生 libxgboost 包覆盖 x64 与 ARM64（win/linux/osx）

## 适用场景

- 在 C#/.NET 项目中训练分类与回归模型
- 不写 Python 的情况下使用 XGBoost 做梯度提升
- 在 .NET 中运行交叉验证并按轮次查看指标

## 场景标签

 · 领域:机器学习/开发工具

## 证据(README 行号)

> L7: .Net wrapper for XGBoost based on the Python API.
> L10: Currently supports `XGBoostClassifier` and `XGBoostRegressor`.
> L56:  packages for cpu for win-x64, linux-x64, osx-x64, and osx-arm64.

## 星数曲线

```mermaid
xychart-beta
    title "mdabros/XGBoostSharp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-27 23 → 2026-12-26 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `59c25d0cc14b` · [字段定义](../../DATASET.md)*
