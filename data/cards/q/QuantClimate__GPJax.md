# QuantClimate/GPJax

⭐ 681 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/QuantClimate/GPJax) · [官网](https://gpjax.quantclimate.com) · 组织维护

**为研究者提供 JAX 生态中的高斯过程建模库**

GPJax 是构建在 JAX 与 Equinox 之上的高斯过程（GP）建模库，接口设计贴近论文中的数学表达，面向需要自行扩展模型的研究者。支持 GEV/HeteroscedasticGEV 极值似然、gpjax.xarray 网格数据、gpjax.state_space 线性时间状态空间模型，并配有从入门到稀疏推断、深度核学习的 Notebook 示例。可通过 PyPI/conda-forge 安装，另提供基于 Polars/pandas 的 skgp 配套库与 JOSS 论文引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 JAX/Equinox 上提供低层高斯过程接口，便于研究者扩展
- 支持 GEV 极值建模、xarray 网格数据与状态空间 GP
- 提供回归、分类、稀疏推断、多输出 GP 等 Notebook 示例
- 配套 skgp 提供 scikit-learn 风格的无 JAX 工作流

## 适用场景

- 为气候或空间数据构建高斯过程回归模型
- 研究稀疏/变分/自然梯度等 GP 加速方法
- 按自定义核函数与似然扩展 GP 模型
- 对网格化数据（xarray）做空间建模与插补

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: GPJax aims to provide a low-level interface to Gaussian process (GP) models in
> L59: `gpjax.xarray` and linear-time state-space models with `gpjax.state_space`. For

## 星数曲线

```mermaid
xychart-beta
    title "QuantClimate/GPJax 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-23", "2026-12-26"]
    y-axis "stars" 674 --> 682
    line [676, 675, 678, 679, 678, 679, 680, 681, 681]
```

2026-11-27 676 → 2026-12-26 681（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ef60deae8cbc` · [字段定义](../../DATASET.md)*
