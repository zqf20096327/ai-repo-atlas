# madrury/py-glm

⭐ 132 · Python · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/madrury/py-glm) · 个人维护

**Python 广义线性模型库：拟合、推断与模拟统计模型**

py-glm 是一个用于在 Python 中拟合、检查和模拟广义线性模型的库。模型使用 Fisher scoring 拟合，支持 R 风格公式（基于 formulaic 库）、offset、频率权重与精度权重、线性约束的 Wald 假设检验、岭正则化与 bootstrap 重采样；fit/predict 采用 sklearn 风格接口，predict 始终返回条件期望估计。需要 Python 3.13+，从 GitHub 安装，缺失值需用户自行处理。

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

- Fisher scoring 拟合，支持 Gaussian/Bernoulli/Poisson/Gamma 等指数族及含散度参数的族
- R 风格模型公式（formulaic），含分类变量、三次样条与状态化变换
- 系数推断：标准误、p 值、置信区间与线性约束/嵌套模型的 Wald 检验
- 模拟模块支持参数与非参数 bootstrap

## 适用场景

- 拟合带 exposure offset 的保险索赔频率模型
- 对回归系数做 Wald 检验与嵌套模型比较
- 用频率/精度权重处理压缩记录或比率数据
- 通过 bootstrap 重采样做非参数推断

## 场景标签

 · 领域:统计学习/机器学习

## 证据(README 行号)

> L3: `py-glm` is a library for fitting, inspecting, and simulating from generalized
> L4: linear models in Python. Models are fit with Fisher scoring, and support R-style
> L6: linear constraints, ridge regularization, and bootstrap resampling.

## 星数曲线

```mermaid
xychart-beta
    title "madrury/py-glm 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-12", "2026-11-19", "2026-11-21", "2026-11-30"]
    y-axis "stars" 130 --> 134
    line [131, 132, 133, 132, 132]
```

2026-10-28 131 → 2026-11-30 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1e3375214e1b` · [字段定义](../../DATASET.md)*
