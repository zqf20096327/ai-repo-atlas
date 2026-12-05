# KevinMusgrave/pytorch-metric-learning

⭐ 6,344 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/KevinMusgrave/pytorch-metric-learning) · [官网](https://kevinmusgrave.github.io/pytorch-metric-learning/) · 个人维护

**给开发者训练/评估嵌入的 PyTorch 度量学习库**

PyTorch 度量学习库，以可组合组件训练嵌入模型：提供对比类损失、难例挖掘器、距离、reducers、正则器与采样器，用户可在自己的训练循环中调用，用于检索、聚类、识别及成对/三元组学习；并包含 NMI/AMI 等检索与聚类评估指标。核心包仅依赖 PyTorch 和 NumPy，Faiss 检索后端与 scikit-learn 聚类指标通过 optional extras 提供。v3 要求 Python 3.12+、PyTorch 2.14+。附任务索引、概念文档、完整示例代码与引用论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可组合的损失、挖掘器、距离、reducer、采样器组件体系
- 检索评估指标与 Faiss 检索后端（optional extras）
- 每个组件标注签名、默认值、tensor 约定与参考论文
- 核心包仅依赖 PyTorch 与 NumPy

## 适用场景

- 训练图像检索用的嵌入模型
- 自监督/对比学习实验中的难例挖掘
- 为聚类或识别任务评估嵌入质量

## 场景标签

 · 领域:机器学习/深度学习

## 证据(README 行号)

> L3: Train embedding models with composable PyTorch losses, hard-example miners,
> L5: retrieval, clustering, recognition, or learning from pairs and triplets.

## 星数曲线

```mermaid
xychart-beta
    title "KevinMusgrave/pytorch-metric-learning 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 6340 --> 6345
    line [6344, 6342, 6343, 6341, 6343, 6342, 6343, 6344, 6344]
```

2026-10-31 6,344 → 2026-12-05 6,344（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `e5937aa6f1f7` · [字段定义](../../DATASET.md)*
