# ikelaiah/mathlib-fp

⭐ 15 · Pascal · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ikelaiah/mathlib-fp) · [官网](https://ikelaiah.github.io/mathlib-fp/) · 个人维护

**Free Pascal 的科学统计与工程数学函数库**

面向 Free Pascal 3.2.2+ 的数值计算库，以单元（unit）形式提供 13 个领域：矩阵代数、统计推断、概率、组合、优化（LP/QP/SOCP）、常微分方程、时间序列（ARIMA/Kalman 滤波）、金融计算、信号处理、几何，以及包含 PLS 回归、聚类、PCA/LDA、随机森林的 MLLib。无第三方运行时依赖，按需引用单个单元；源码直接加入编译单元路径即可使用，另提供 53 个可运行示例、Lazarus 包与离线文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个领域单元可独立使用，无第三方运行时依赖
- MLLib 提供 PLS 回归、分类、聚类、PCA/LDA、森林与精确近邻
- TimeSeriesLib 含 ARIMA、异常检测与多变量 Kalman 滤波
- 53 个带注释的可运行示例与自动化测试套件

## 适用场景

- 在 Lazarus/FPC 项目中做矩阵运算与方程求解
- 为传感器数据做 Kalman 滤波与异常检测
- 在无外部依赖约束环境下做统计与优化计算

## 场景标签

 · 领域:科学计算/开发库

## 证据(README 行号)

> L6:  Scientific, statistical, financial, engineering, and machine-learning tools—with no third-party runtime dependencie
> L145: |MLLib|PLS regression for correlated predictors, leakage-safe preprocessing, regression/classification, typed clus

## 星数曲线

```mermaid
xychart-beta
    title "ikelaiah/mathlib-fp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c2bd375cdcba` · [字段定义](../../DATASET.md)*
