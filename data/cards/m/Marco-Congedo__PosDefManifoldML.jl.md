# Marco-Congedo/PosDefManifoldML.jl

⭐ 26 · Julia · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Marco-Congedo/PosDefManifoldML.jl) · 组织维护

**正定矩阵黎曼流形机器学习分类的 Julia 库**

基于 Julia 的机器学习包，对实数或复数正定矩阵所在的黎曼流形 P 上的数据进行分类。支持两条路径：直接在流形上运算的黎曼最小距离均值（MDM）分类器，以及将数据投影到切空间后使用标准欧氏方法（弹性网逻辑回归、岭回归/Lasso、多种 SVM）。切空间模型也可用于传统特征向量，作为 GLMNet.jl 与 LIBSVM.jl 的接口。基于 PosDefManifold.jl 构建，通过 Julia REPL 的 Pkg 安装。作者来自法国 CNRS 与格勒诺布尔阿尔卑斯大学，主题标签涉及脑机接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流形上直接运算的 MDM 分类器
- 切空间投影后支持弹性网逻辑回归与多种 SVM 分类器
- 切空间模型兼容传统欧氏特征向量
- 基于 PosDefManifold.jl、GLMNet.jl、LIBSVM.jl 构建

## 适用场景

- 对 EEG 协方差矩阵等 SPD 矩阵数据做分类
- 在黎曼几何框架下使用 LDA/SVM 等标准分类器
- 需要 GLMNet 与 LIBSVM 接口处理对称正定数据的研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **PosDefManifoldML** is a **Julia** package for classifying data in the **Riemannian manifolds** **P** of real or co
> L7: For the time being, **PosDefManifoldML** implements the Riemannian **Minimum Distance to Mean (MDM)**
> L19:  ]add PosDefManifold PosDefManifoldML

## 星数曲线

```mermaid
xychart-beta
    title "Marco-Congedo/PosDefManifoldML.jl 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-01 26 → 2026-12-31 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8373dcce4ea1` · [字段定义](../../DATASET.md)*
