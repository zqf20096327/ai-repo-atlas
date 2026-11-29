# madrury/py-glm

⭐ 132 · Python · BSD-3-Clause · 推送 2026-11-28 · [GitHub](https://github.com/madrury/py-glm) · 个人维护

**Python 广义线性模型库：拟合、推断与模拟**

用 Fisher scoring 拟合广义线性模型的 Python 库，支持多种指数族分布、R 风格公式（基于 formulaic）、offset、频率/精度两种权重、线性约束假设检验、ridge 正则化与 bootstrap 重采样。拟合与预测采用 sklearn 风格接口，predict 始终返回条件期望。提供系数推断、Wald 检验、嵌套模型检验及模型模拟模块；缺失值需用户自行处理。要求 Python 3.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种指数族（Gaussian/Bernoulli/Poisson/Exponential/Gamma/QuasiPoisson）拟合
- R 风格模型公式与状态化变换，类别新水平显式报错
- 频率权重与精度权重两种加权方式，支持 offset
- 系数推断、线性约束 Wald 检验与参数/非参数 bootstrap

## 适用场景

- 对计数/比例等非正态响应做回归建模
- 车险等精算场景下用 offset 与暴露期建模费率
- 对回归系数做假设检验与置信区间推断
- 通过 bootstrap 评估估计的稳定性

## 场景标签

 · 领域:统计学习/机器学习

## 证据(README 行号)

> L3: `py-glm` is a library for fitting, inspecting, and simulating from generalized
> L6: linear constraints, ridge regularization, and bootstrap resampling.

## 星数曲线

```mermaid
xychart-beta
    title "madrury/py-glm 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-11-12", "2026-11-19", "2026-11-21", "2026-11-29"]
    y-axis "stars" 130 --> 134
    line [131, 132, 133, 132, 132]
```

2026-10-27 131 → 2026-11-29 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `145b98221692` · [字段定义](../../DATASET.md)*
