# kraina-ai/srai

⭐ 402 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/kraina-ai/srai) · [官网](https://kraina-ai.github.io/srai/) · 组织维护

**地理空间机器学习 Python 库：区域划分与空间嵌入**

面向地理空间机器学习的 Python 工具库，聚焦矢量几何数据：提供 OSM/Overture Maps 数据下载、路网与 GTFS 特征提取、基于 H3/S2/Voronoi 等算法的区域划分，以及 Hex2Vec、GTFS2Vec、CountEmbedder 等多种嵌入方法（部分基于 PyTorch，API 仿 scikit-learn 估计器风格）。附带下游任务数据集与基准模块、预训练模型下载、可视化工具。以 pip 安装，可选依赖按功能拆分为 extras；README 注明库处于活跃开发中，次版本间可能有不兼容变更。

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

- 多种区域划分算法：H3、S2、A5、Voronoi、行政边界
- 多种空间嵌入方法（Hex2Vec/GTFS2Vec/Highway2Vec 等）统一 API
- OSM/Overture Maps/GTFS 多源数据加载器
- 提供预训练模型与下游任务数据集及基准模块

## 适用场景

- 为城市区域生成空间嵌入向量用于下游机器学习任务
- 下载并处理指定区域的 OpenStreetMap 或 Overture Maps 数据
- 将城市划分成小区域并比较区域间的交通供给特征
- 使用公开数据集和基准评估空间表示方法

## 场景标签

 · 领域:地理空间/机器学习

## 证据(README 行号)

> L19: Project **Spatial Representations for Artificial Intelligence** (`srai`) is a Python library for geospatial machine
> L29: * **Embedding** - embedding regions into a vector space based on different spatial features, and using different al

## 星数曲线

```mermaid
xychart-beta
    title "kraina-ai/srai 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 392 --> 403
    line [394, 393, 394, 402, 402]
```

2026-11-20 394 → 2026-12-19 402（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `300bd4e8e1ca` · [字段定义](../../DATASET.md)*
