# erdogant/clusteval

⭐ 71 · Jupyter Notebook · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/erdogant/clusteval) · [官网](https://erdogant.github.io/clusteval) · 个人维护

**Python 无监督聚类评估库：给出最优聚类数与标签**

clusteval 是一个用于无监督聚类验证的 Python 包：评估检测到的聚类，并返回具有最优聚类倾向、聚类数量与聚类质量的簇标签。实现 silhouette、dbindex、derivative 三种评估策略，支持 agglomerative、kmeans、dbscan、hdbscan 四种聚类方法。通过 PyPI 安装，提供文档站、示例（含 Colab 打开入口）与 API 参考，请求学术引用，由个人维护者 Erdogan Taskesen 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种评估策略：silhouette、dbindex、derivative
- 支持 agglomerative、kmeans、dbscan、hdbscan 四种聚类方法
- 自动返回最优聚类数与簇标签
- 提供文档站、示例与 Colab 入口

## 适用场景

- 为数据集选择最优聚类数量
- 对比不同聚类方法（DBSCAN/HDBSCAN 等）的聚类质量
- 聚类分析结果的定量验证

## 场景标签

 · 领域:机器学习/聚类评估

## 证据(README 行号)

> L20: ``clusteval`` is a python package that is developed to evaluate detected clusters and return the cluster labels tha

## 星数曲线

```mermaid
xychart-beta
    title "erdogant/clusteval 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-21", "2026-12-28"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-11-29 70 → 2026-12-28 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `de2d7329cdb9` · [字段定义](../../DATASET.md)*
