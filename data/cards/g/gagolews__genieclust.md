# gagolews/genieclust

⭐ 74 · C++ · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/gagolews/genieclust) · [官网](https://genieclust.gagolewski.com/) · 个人维护

**为数据分析师提供快速鲁棒的层次聚类算法（R/Python 包）**

实现 Genie 层次聚类算法的 R 与 Python 包：基于欧氏最小生成树自底向上合并簇，通过把最小簇并入最近邻来抑制失衡簇的形成；支持百万级点、多簇数的极端聚类任务，并可通过互可达距离作为 HDBSCAN * 的替代。另提供外部/内部聚类有效性指标、不平等度量，配合 Deadwood 可作离群点检测。Python 提供 scikit-learn 风格 API，R 兼容 stats::hclust()。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Genie 层次聚类：基于欧氏最小生成树，防止失衡簇形成
- 支持互可达距离，可识别任意簇数或完整层次，无需 DBSCAN 的 eps 参数
- 提供 scikit-learn 风格 Python API 与兼容 stats::hclust() 的 R 接口
- 附带调整 Rand、Silhouette 等内外部聚类有效性指标

## 适用场景

- 对大规模数据集做层次聚类并输出完整树状图
- 在噪声数据上寻找密度型簇（替代 HDBSCAN* 的用法）
- 计算聚类结果与真实标签的相似度指标
- 结合 Deadwood 做离群点检测

## 场景标签

 · 领域:机器学习/数据挖掘

## 证据(README 行号)

> L16: *Genie* is a robust hierarchical clustering algorithm
> L101: labels = g.fit_predict(X)
> L43: of points can be completed in minutes. Therefore, it is well suited to solving

## 星数曲线

```mermaid
xychart-beta
    title "gagolews/genieclust 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-19", "2026-12-03"]
    y-axis "stars" 73 --> 76
    line [75, 74, 74]
```

2026-10-31 75 → 2026-12-03 74（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7dedcfb6e2c7` · [字段定义](../../DATASET.md)*
