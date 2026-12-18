# Kanto-h/spotify-kmeans-clustering

⭐ 7 · Jupyter Notebook · 推送 2026-12-12 · [GitHub](https://github.com/Kanto-h/spotify-kmeans-clustering) · 个人维护

**对热门 Spotify 曲目按音频特征做 K-Means 聚类的分析笔记本**

一个 Jupyter Notebook 数据挖掘项目：读取 Kaggle 的 Ultimate Spotify Tracks DB（232,725 首），筛选流行度≥85 的 417 首，标准化 11 个数值特征，用肘部法则在 k=2–15 之间选簇数，最终以 k=5 运行 K-Means；并生成前三个主成分（PCA）的交互式 3D 聚类视图与簇中心 z-score 热力图，用于解读各簇共性。数据集通过 kagglehub 自动下载，可能需要 Kaggle 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- K-Means 聚类流程含肘部法则选 k（2–15）
- PCA 前三主成分的交互式 3D 聚类视图
- 簇中心 z-score 热力图描述各簇特征共性
- 数据集经 kagglehub 自动下载（232,725 首）

## 适用场景

- 对热门歌曲的音频特征做聚类分析并可视化
- 学习 K-Means、肘部法则与 PCA 的组合实践
- 按聚类结果归纳不同类型热门曲目的特征画像

## 场景标签

 · 领域:数据科学/机器学习分析

## 证据(README 行号)

> L3: Clustering popular Spotify tracks by their audio features with K-Means.
> L10: - K-Means with `k=5`.
> L27: pip install -r requirements.txt

## 星数曲线

```mermaid
xychart-beta
    title "Kanto-h/spotify-kmeans-clustering 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-14 7 → 2026-12-18 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `121c8c8decee` · [字段定义](../../DATASET.md)*
