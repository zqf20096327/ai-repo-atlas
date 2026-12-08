# juliennonin/variational-gaussian-mixture

⭐ 16 · Python · 推送 2026-12-05 · [GitHub](https://github.com/juliennonin/variational-gaussian-mixture) · 个人维护

**变分贝叶斯高斯混合模型的Python实现与对比**

实现并对比 Corduneanu & Bishop (2001) 与 PRML 10.2.1 中的两种变分贝叶斯高斯混合模型，分别以 `VariationalGaussianMixtureCB` 与 `VariationalGaussianMixture` 两个类提供。README 展示 Old Faithful 数据上的用法：标准化数据、指定分量数 K、kmeans 初始化后 fit 训练，并可视化结果。面向学习/研究变分推断与模型选择的用户。安装需 git clone 源码并用 uv 同步环境（Python ≥ 3.14），依赖写在 pyproject.toml。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Corduneanu & Bishop 2001 与 PRML 10.2.1 两种变分贝叶斯 GMM
- 支持 kmeans 初始化、迭代绘图展示与 ELBO 计算
- 以 Python 模块形式提供，uv 管理环境

## 适用场景

- 学习/复现 PRML 10.2.1 的变分贝叶斯 GMM
- 在数据上做混合分布的贝叶斯模型选择实验

## 场景标签

 · 领域:机器学习/概率模型

## 证据(README 行号)

> L3: Two Variational Bayesian Gaussian mixture models proposed in [1] and [2] are compared. Their graphical models are re
> L28: Apply a Bayesian GMM (`mixture.VariationalGaussianMixtureCB` or `mixture.VariationalGaussianMixture`)

## 星数曲线

```mermaid
xychart-beta
    title "juliennonin/variational-gaussian-mixture 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-06 16 → 2026-12-08 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `93e0760cb0bd` · [字段定义](../../DATASET.md)*
