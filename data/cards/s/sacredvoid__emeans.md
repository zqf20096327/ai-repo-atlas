# sacredvoid/emeans

⭐ 3 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/sacredvoid/emeans) · 个人维护

**为 scikit-learn 用户提供 CPU 上更快的 KMeans 替代实现**

基于 e-means 算法（Bessa et al., arXiv:2611.09501）的 Python 包，作为 sklearn.cluster.KMeans 的同 API 替代实现，纯 numpy/scipy、仅运行于 CPU。机制：以 mini-batch 更新质心并用指数移动平均维护、步长余弦调度、末期均值收尾、按 n/k/epochs 用拟合的 scaling law 自动选 batch size 与步长。默认配置将论文原配方改为子样本 k-means++ 初始化并关闭 revival，以避免离群点与坏种子的失败模式；README 给出与 sklearn Lloyd 的损失/耗时对比基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 sklearn KMeans 同 API：fit/predict/transform 及 cluster_centers_、labels_ 等属性
- mini-batch 指数移动平均更新质心，3 轮数据遍历替代 Lloyd 的 25 轮
- scaling law 自动选取 batch size 与步长，无参数可调项
- 纯 numpy/scipy 实现，无需 Faiss 或 GPU

## 适用场景

- 在笔记本或 CPU 服务器上对 20 万行级数据做大规模 k-means 聚类
- 替换现有 scikit-learn 代码中的 KMeans 以缩短训练时间
- 将嵌入向量量化到数千个质心

## 场景标签

 · 领域:机器学习/聚类算法

## 证据(README 行号)

> L3: A drop-in replacement for `sklearn.cluster.KMeans` based on **e-means**
> L31: km = EMeans(n_clusters=1024).fit(X)      # same API as sklearn KMeans

## 星数曲线

```mermaid
xychart-beta
    title "sacredvoid/emeans 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `35829e7007ef` · [字段定义](../../DATASET.md)*
