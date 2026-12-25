# yetalit/Mojmelo

⭐ 84 · Mojo · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/yetalit/Mojmelo) · [官网](https://yetalit.github.io/Mojmelo/index.html) · 个人维护

**给 Mojo 开发者的纯 Mojo 机器学习算法库**

以纯 Mojo 从零实现多种机器学习算法：回归（线性/多项式/逻辑）、KNN、KMeans、HDBSCAN、DBSCAN、SVM、三种朴素贝叶斯、决策树、随机森林、GBDT、PCA，以及 normalize、MinMaxScaler、StandardScaler、KFold、GridSearchCV、LabelEncoder 等预处理工具。面向使用 Mojo 语言的开发者，安装后需运行 setup 流程，其中包含 CPU 缓存基准测试；README 附 AMD Zen 4 上与 sklearn 等库的耗时与指标对比表。要求 mojo-compiler 1.3.0 或更高版本。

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

- 纯 Mojo 实现的监督/无监督/降维算法集合
- 提供 Pixi、PyPI、源码三种安装方式
- setup 流程含 CPU 缓存基准测试
- 附 AMD Zen 4 平台基准测试数据表

## 适用场景

- 在 Mojo 项目中直接调用经典机器学习算法
- 需要不依赖 Python 运行时的 ML 算法实现
- 作为 Mojo 语言实现 ML 算法的源码参考

## 场景标签

 · 领域:机器学习/算法库

## 证据(README 行号)

> L16: The name `Mojmelo` is derived from the "Mojo Machine Learning" expression. It includes the implementation of Machin
> L17: Here is the list of the algorithms:
> L51: * mojo-compiler 1.3.0 or later

## 星数曲线

```mermaid
xychart-beta
    title "yetalit/Mojmelo 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 83 --> 85
    line [84, 84]
```

2026-11-26 84 → 2026-12-25 84（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9ea4b56425ca` · [字段定义](../../DATASET.md)*
