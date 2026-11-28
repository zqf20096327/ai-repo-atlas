# sylvaticus/BetaML.jl

⭐ 108 · Julia · MIT · 推送 2026-11-05 · [GitHub](https://github.com/sylvaticus/BetaML.jl) · 个人维护

**Julia 机器学习算法库：分类、聚类、插补与降维一站式实现**

纯 Julia 实现的机器学习工具包，提供感知机、决策树、随机森林、神经网络、KMeans/KMedoids、高斯混合、多种缺失值插补器、PCA/AutoEncoder 及 One-Hot 编码器等 25 个模型，含 MLJ 接口；也可通过 juliacall/R 的 JuliaCall 在 Python/R 中调用。所有模型在本仓库内实现，非第三方封装。定位偏教学/研究，代码可读性优先，仅支持 CPU 与内存可容纳的数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个模型覆盖分类、回归、聚类、插补、降维与特征重要性
- 纯 Julia 实现并支持 MLJ 接口与 Python/R 绑定调用
- 全部模型仅用 CPU 运行，不依赖第三方模型封装
- 另有配套理论笔记仓库 MITx_6.86x

## 适用场景

- 在 Julia 中训练分类/回归模型完成结构化数据预测
- 对含缺失值的数据做多类插补（Simple/GMM/随机森林/General）
- 用 KMeans、KMedoids 或高斯混合做硬/软聚类
- 教学与科研场景下阅读、修改并贡献 ML 算法实现

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L7: The **Beta Machine Learning Toolkit** is a package including many algorithms and utilities to implement machine lear
> L50: All models are implemented entirely in Julia and are hosted in the repository itself (i.e. they are not wrappers of
> L94: The focus of the library is skewed toward user-friendliness rather than computational efficiency. While the code is

## 星数曲线

```mermaid
xychart-beta
    title "sylvaticus/BetaML.jl 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-11-10", "2026-11-28"]
    y-axis "stars" 106 --> 109
    line [107, 108, 108]
```

2026-10-26 107 → 2026-11-28 108（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `22161ee04c48` · [字段定义](../../DATASET.md)*
