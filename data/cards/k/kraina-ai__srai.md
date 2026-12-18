# kraina-ai/srai

⭐ 402 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kraina-ai/srai) · [官网](https://kraina-ai.github.io/srai/) · 组织维护

**地理空间机器学习 Python 库：获取空间数据并生成区域嵌入**

面向地理空间机器学习的 Python 库，聚焦矢量几何数据。功能覆盖 OSM/Overture Maps 数据下载、矢量数据处理、GTFS 特征提取、区域化切分（H3/S2/Voronoi/行政边界）与区域嵌入（Hex2Vec、GTFS2Vec、CountEmbedder、Highway2Vec 等，部分基于 PyTorch），并提供下游任务数据集与基准模块。通过 pip 安装，含可选依赖组；README 声明库处于重度开发中，小版本间可能出现破坏性变更。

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

- OSM/OvertureMaps 数据下载与矢量数据处理工具
- 多种区域化算法（Uber H3、Google S2、Voronoi、行政边界）
- 多种区域嵌入方法，统一 API，部分兼容 scikit-learn 用法
- 提供预训练模型下载与下游任务数据集/基准模块

## 适用场景

- 为指定区域下载并处理 OpenStreetMap 数据
- 将城市区域切分为微区域并生成向量嵌入
- 从 GTFS 数据提取公共交通特征
- 使用公开数据集做地理空间下游任务基准测试

## 场景标签

 · 领域:地理空间机器学习/数据科学

## 证据(README 行号)

> L19: Project **Spatial Representations for Artificial Intelligence** (`srai`) is a Python library for geospatial machine
> L29: * **Embedding** - embedding regions into a vector space based on different spatial features, and using different al

## 星数曲线

```mermaid
xychart-beta
    title "kraina-ai/srai 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 392 --> 403
    line [394, 393, 394, 402, 402]
```

2026-11-19 394 → 2026-12-18 402（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `40269a0e26ee` · [字段定义](../../DATASET.md)*
