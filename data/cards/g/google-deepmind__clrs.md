# google-deepmind/clrs

⭐ 558 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/google-deepmind/clrs) · 组织维护

**算法推理研究者的图神经网络基准（30 种算法）**

DeepMind 维护的 CLRS 算法推理基准：以图表示实现源自《算法导论》的 30 种经典算法（排序、搜索、动态规划、图算法、字符串、几何），通过控制输入分布自动生成输入/输出对，并附带暴露算法内部状态的 hints 轨迹。提供 train/eval/test 轨迹划分（训练规模 16、测试规模 64）用于评估分布外泛化。附 JAX 实现的多种 GNN 基线处理器（Deep Sets、GAT、MPNN、Pointer Graph Networks 等），支持添加新算法与用 tfds 生成自定义数据集，另有面向语言模型的 CLRS-Text 文本变体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLRS-30 基准涵盖排序、搜索、图论、动态规划等 30 种经典算法
- 提供带 hints 的算法执行轨迹，暴露内部状态用于区分同类算法
- JAX 实现的 6 种 GNN 基线处理器，可通过 processors.py 扩展
- CLRS-Text 文本变体用于训练与评测语言模型的算法推理能力

## 适用场景

- 评测 GNN 模型在算法推理任务上的分布外泛化能力
- 训练通用神经算法学习器
- 实现并对比新的图神经网络处理器
- 评测语言模型的算法推理能力（CLRS-Text）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: CLRS Algorithmic Reasoning Benchmark (CLRS) consolidates and extends previous
> L6: work toward evaluation algorithmic reasoning by providing a suite of
> L64: For each algorithm, we provide a canonical set of *train*, *eval* and *test*
> L214: Most recently, we are offering **CLRS-Text**,

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/clrs 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 549 --> 559
    line [552, 550, 552, 554, 555, 556, 557, 558, 558]
```

2026-11-02 552 → 2026-12-05 558（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4516c181040b` · [字段定义](../../DATASET.md)*
