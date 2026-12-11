# USACE-RMC/Numerics

⭐ 35 · C# · 0BSD · 推送 2026-12-04 · [GitHub](https://github.com/USACE-RMC/Numerics) · 组织维护

**USACE 开发的 .NET/Python 数值计算与统计推断库**

由美国陆军工程兵团风险管理中心开发的免费开源数值计算库，覆盖概率分布（43 种单变量分布与 copula）、统计检验、贝叶斯 MCMC 采样（含 HMC/NUTS 等 7 种算法）、优化（L-BFGS-B、CMA-ES 等）与机器学习方法（高斯过程、随机森林等），面向水文与风险评估应用。以 NuGet 包发布 .NET 版本，另通过 PyPI 发布带类型化包装的 pynumerics，两者共享同一 DLL。需要 .NET 10 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | 0BSD |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 种单变量分布、copula 与区域频率分析
- MCMC 采样支持 RWMH、DE-MCz、HMC、NUTS、Gibbs 等算法
- 机器学习模块含高斯过程回归、随机森林、GMM、k-means 等
- 同时提供 .NET（NuGet）与 Python（PyPI）两套接口

## 适用场景

- 水文频率分析与风险评估建模
- 贝叶斯参数估计与 MCMC 不确定性量化
- 在 .NET 应用中调用统计分布与优化求解器
- 用 Python 包装进行统计与采样计算

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: ***Numerics*** is a free and open-source numerical computing library for .NET developed by the U.S. Army Corps of E
> L56: |Machine Learning|GLM, elastic net, Gaussian process regression, kriging, decision trees, random forests, KNN, naiv

## 星数曲线

```mermaid
xychart-beta
    title "USACE-RMC/Numerics 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-12 34 → 2026-12-11 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bd5b061b8fb8` · [字段定义](../../DATASET.md)*
