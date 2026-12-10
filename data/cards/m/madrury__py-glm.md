# madrury/py-glm

⭐ 132 · Python · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/madrury/py-glm) · 个人维护

**Python 广义线性模型拟合库：含推断、公式与加权**

py-glm 提供 Python 中广义线性模型的拟合、检验与模拟：用 Fisher scoring 拟合，支持 R 风格公式（基于 formulaic）、offset、频率权重与精度权重、线性约束的 Wald 检验、ridge 正则化与 bootstrap 重采样。拟合与预测接口采用 sklearn 风格，但 predict 始终返回条件期望而非类别标签。支持多种指数族及含离散参数的族（QuasiPoisson、Gamma）。需 Python 3.13+，从 GitHub 安装，示例为教程 notebook。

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

- Fisher scoring 拟合，支持 R 风格模型公式与 offset、频率/精度两种权重
- 线性约束的 Wald 检验，支持约束式与嵌套模型两种指定方式
- 系数估计、协方差、标准误、p 值与置信区间的参数推断输出
- 支持 ridge 正则化与 bootstrap 重采样

## 适用场景

- 车险等带暴露期的计数数据建模（Poisson GLM + offset）
- 对回归系数做假设检验与置信区间推断
- 带类别变量与样条变换的表格数据回归

## 场景标签

 · 领域:统计学习/机器学习

## 证据(README 行号)

> L3: `py-glm` is a library for fitting, inspecting, and simulating from generalized
> L5: model formulas, offsets, frequency and precision weights, hypothesis tests on

## 星数曲线

```mermaid
xychart-beta
    title "madrury/py-glm 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-19", "2026-11-21", "2026-12-10"]
    y-axis "stars" 130 --> 134
    line [131, 132, 133, 132, 132]
```

2026-11-11 131 → 2026-12-10 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `35b2fb0f6f98` · [字段定义](../../DATASET.md)*
