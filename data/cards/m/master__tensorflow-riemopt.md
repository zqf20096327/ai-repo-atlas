# master/tensorflow-riemopt

⭐ 110 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/master/tensorflow-riemopt) · [官网](https://tensorflow-riemopt.readthedocs.io/en/latest/) · 个人维护

**给 TensorFlow 用户做黎曼流形约束优化的库**

基于 TensorFlow 的流形约束优化库，实现微分几何核心概念：流形、黎曼度量及其指数/对数映射、测地线、收缩与传输，对无闭式解的流形提供数值近似。内置 15 种流形（双曲、SPD、Stiefel、Grassmann 等），其优化器可作为 Keras 优化器的即插即用替换，支持稀疏/稠密更新与 Eager/Graph 两种模式，另提供流形嵌入层。附 ANTHEM、SPDNet、LieNet、GrNet 四个示例，MIT 许可，经 PyPI 或源码安装。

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

- 15 种流形实现（双曲空间、SPD 矩阵、Stiefel、Grassmann 等）
- 黎曼 SGD/Adam/RMSProp 优化器可直接替换 Keras 优化器
- 支持稀疏与稠密更新的 Eager 和 Graph 模式
- 附 4 个论文复现示例与 JOSS 论文

## 适用场景

- 在双曲或 SPD 流形上训练嵌入层与神经网络
- 复现黎曼深度学习论文（SPDNet、LieNet、GrNet 等）
- 对矩阵参数施加几何约束的优化实验

## 场景标签

 · 领域:机器学习/数学优化库

## 证据(README 行号)

> L12: A library for manifold-constrained optimization in TensorFlow.
> L77:  Constrained optimization algorithms work as drop-in replacements for Keras

## 星数曲线

```mermaid
xychart-beta
    title "master/tensorflow-riemopt 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 109 --> 112
    line [111, 110, 110]
```

2026-11-25 111 → 2026-12-24 110（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `10e0b50615bd` · [字段定义](../../DATASET.md)*
