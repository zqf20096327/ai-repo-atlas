# yetalit/Mojmelo

⭐ 84 · Mojo · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/yetalit/Mojmelo) · [官网](https://yetalit.github.io/Mojmelo/index.html) · 个人维护

**Mojo 开发者的纯 Mojo 机器学习算法库**

以纯 Mojo 从零实现的机器学习算法集合，涵盖回归、分类、聚类、SVM、决策树、随机森林、GBDT、PCA 及归一化/编码等预处理工具。安装后需运行 setup 流程（可能含 CPU 缓存基准测试），以 Mojo 包形式在项目中 import 使用。要求 mojo-compiler 1.3.0+；README 提供 AMD Zen 4 平台与 sklearn 等库的运行时间与准确率对比数据。可选安装 Numpy、Pandas、Scikit-learn、Matplotlib 以提升易用性和运行测试。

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

- 纯 Mojo 实现的 ML 算法集：线性/多项式/逻辑回归、KNN、KMeans、HDBSCAN、DBSCAN、SVM、朴素贝叶斯、决策树、随机森林、GBDT、PCA
- 预处理工具：normalize、MinMaxScaler、StandardScaler、KFold、GridSearchCV、LabelEncoder
- 三种安装方式：Pixi CLI、PyPI CLI、源码安装，均含 setup 流程
- 提供与 sklearn/fast_hdbscan 的基准测试数据表

## 适用场景

- 在 Mojo 项目中使用无 Python 依赖的机器学习算法
- 需要对聚类、树模型等算法做训练与预测
- 查找 KMeans/HDBSCAN/DBSCAN 等算法的 Mojo 实现参考

## 场景标签

 · 领域:机器学习/算法库

## 证据(README 行号)

> L16: The name `Mojmelo` is derived from the "Mojo Machine Learning" expression. It includes the implementation of Machin
> L18: * Linear Regression

## 星数曲线

```mermaid
xychart-beta
    title "yetalit/Mojmelo 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 83 --> 85
    line [84, 84]
```

2026-11-13 84 → 2026-12-12 84（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f8f8ae5e6d7a` · [字段定义](../../DATASET.md)*
