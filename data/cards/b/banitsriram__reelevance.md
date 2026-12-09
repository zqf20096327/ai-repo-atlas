# banitsriram/reelevance

⭐ 10 · Python · MIT · 推送 2026-05-30 · [GitHub](https://github.com/banitsriram/reelevance) · [官网](https://github.com/banitsriram/movie-recomendation-system-) · 个人维护

**基于电影内容的推荐器：输入喜欢的片名，返回相似影片**

基于 TMDB 5000 电影数据集的内容推荐器：将类型、关键词、剧情概述合成文本后经 TF-IDF 向量化，用余弦相似度推荐 10 部相似影片，支持模糊片名匹配；另提供 KMeans 聚类、贝叶斯加权评分排序、5 张可视化图表与菜单式交互 CLI。评估用内容相关性指标（genre hit-rate@10）对比随机与热门基线。限制：纯内容匹配、无个性化，相似度矩阵每次启动重建。以 Python 源码形式提供，MIT 许可。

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

- TF-IDF + 余弦相似度的内容推荐，带模糊片名回退
- KMeans 聚类（PCA 降维）与贝叶斯加权评分排序
- evaluate.py 输出对比随机/热门基线的内容相关性评估
- 菜单式交互 CLI，无需命令行参数

## 适用场景

- 输入喜欢的片名查找类型/剧情相似的影片
- 按类型浏览贝叶斯加权评分最高的电影
- 复现推荐算法与传统基线的对比实验

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: A content-based movie recommender built on the TMDB 5000 Movies dataset. Tell it a movie you like and it suggests s
> L32: - **Recommend by title** — finds the 10 most similar movies using TF-IDF + cosine similarity over a combined "soup"

## 星数曲线

```mermaid
xychart-beta
    title "banitsriram/reelevance 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3fe67bd87f22` · [字段定义](../../DATASET.md)*
