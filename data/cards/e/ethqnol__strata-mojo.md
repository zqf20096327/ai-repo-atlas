# ethqnol/strata-mojo

⭐ 14 · Mojo · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ethqnol/strata-mojo) · [官网](https://strata-ml.dev/) · 个人维护

**给 Mojo 开发者的 scikit-learn 风格机器学习算法库**

用 Mojo 编写的原生机器学习与线性代数库，提供 scikit-learn 兼容的估计器接口、稠密/稀疏矩阵容器、零拷贝二进制序列化与可组合 Pipeline。实现覆盖线性模型、朴素贝叶斯、决策树与集成、聚类、SVM、高斯混合、降维、预处理、模型选择与评估指标，使用 SIMD 与 LAPACK/BLAS 加速。安装通过 Pixi 从 Modular Community 渠道完成，部分求解器需传递 LAPACK/BLAS 链接参数。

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

- scikit-learn 风格估计器接口（fit/transform/predict）与可组合 Pipeline
- 稠密 Matrix 与 CSR/CSC 稀疏矩阵、零拷贝视图与二进制模型持久化
- 纯 Mojo 路径零外部依赖，LAPACK/BLAS 加速求解器可选启用
- NumPy 与 SciPy 稀疏数组互转

## 适用场景

- 在 Mojo 项目中训练分类、回归与聚类模型
- 替代 Python 环境做原生 SIMD/BLAS 级矩阵运算
- 对模型做二进制序列化保存与加载
- 执行交叉验证与网格/随机超参搜索

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Strata is a native machine learning and linear algebra library written in Mojo. It provides scikit-learn-compatible 
> L150: - **`strata.linear_model`**: `LinearRegression`, `Ridge`, `Lasso` (coordinate descent), `ElasticNet`, `LogisticReg

## 星数曲线

```mermaid
xychart-beta
    title "ethqnol/strata-mojo 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b6ae5a9e7d22` · [字段定义](../../DATASET.md)*
