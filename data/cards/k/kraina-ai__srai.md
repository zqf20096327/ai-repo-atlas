# kraina-ai/srai

⭐ 403 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kraina-ai/srai) · [官网](https://kraina-ai.github.io/srai/) · 组织维护

**地理空间机器学习 Python 库：区域划分与空间嵌入**

srai 是面向地理空间机器学习的 Python 库，聚焦矢量几何数据，提供空间数据获取（OSM、Overture Maps、GTFS、路网）、区域划分（H3、S2、A5、Voronoi、行政边界）、区域嵌入（Hex2Vec、GTFS2Vec、CountEmbedder、Highway2Vec 等，可用 PyTorch 模型）以及下游任务数据集与基准模块，并附带可视化工具。嵌入器采用类似 scikit-learn 的 fit API，部分方法提供预训练模型下载。库处于快速开发期，次版本间可能有破坏性变更；安装为 pip，另有按功能拆分的可选依赖组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OSM / Overture Maps / GTFS 多源空间数据下载与处理
- 5 种区域划分器（H3、S2、A5、Voronoi、行政边界）
- 多种嵌入算法（hex2vec、GTFS2Vec、CountEmbedder、Highway2Vec 等），支持 PyTorch 模型
- 提供下游任务数据集、基准模块与预训练模型

## 适用场景

- 将城市区域嵌入为向量用于下游机器学习任务
- 下载并处理指定区域的 OpenStreetMap / Overture Maps 数据
- 把一个区域按 H3/Voronoi 等方法划分为微区域
- 从 GTFS 数据提取公共交通特征

## 场景标签

 · 领域:地理空间/机器学习

## 证据(README 行号)

> L19: Project **Spatial Representations for Artificial Intelligence** (`srai`) is a Python library for geospatial machine
> L29: * **Embedding** - embedding regions into a vector space based on different spatial features, and using different al

## 星数曲线

```mermaid
xychart-beta
    title "kraina-ai/srai 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-17", "2027-01-01", "2027-01-02"]
    y-axis "stars" 392 --> 404
    line [393, 394, 402, 403, 403]
```

2026-12-04 393 → 2027-01-02 403（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `db7d315f66e8` · [字段定义](../../DATASET.md)*
