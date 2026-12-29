# rasidi3112/hybrid-quantum-classifier

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-11-27 · [GitHub](https://github.com/rasidi3112/hybrid-quantum-classifier) · 个人维护

**给 QML 研究者的混合 CNN+4 比特量子变分分类器基准实验**

用 PyTorch + PennyLane 端到端训练的混合模型：小型 CNN 将 MNIST/Fashion-MNIST 图像压缩为 4 个特征，4 比特 6 层变分量子电路作为分类头，与容量匹配的经典基线在 4 个任务 × 5 个种子下对比。支持角度编码、StronglyEntanglingLayers 与 hardware-efficient 两种 ansatz、可选数据重上传与退极化噪声训练、三种梯度方法（backprop/adjoint/parameter-shift）。README 明确声明未观察到量子优势，属于方法学与工程研究。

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

- CNN 压缩至 4 特征 + 4 比特变分电路端到端训练
- 容量匹配经典基线、5 种子配对统计的基准协议
- 三种梯度方法（backprop/adjoint/parameter-shift）一致性有测试保障
- 可选数据重上传与退极化噪声模型（default.mixed）

## 适用场景

- 在 MNIST/Fashion-MNIST 上复现混合量子-经典分类实验
- 研究量子电路头的可训练性与噪声敏感性
- 学习容量匹配的 QML 基准评测方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A small CNN compresses each MNIST / Fashion-MNIST image to four numbers; a 4-qubit variational quantum circuit cla
> L14: > **TL;DR.** Four tasks (MNIST 0 vs 1, MNIST 0–3, Fashion-MNIST T-shirt vs Shirt, Fashion-MNIST 0–3), 5 seeds each.
> L73: The scale $\pi$ maps $[-1, 1]$ one-to-one onto a full great circle of the Bloch sphere ($\theta \in [-\pi, \pi]$), 

## 星数曲线

```mermaid
xychart-beta
    title "rasidi3112/hybrid-quantum-classifier 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b73186cadd02` · [字段定义](../../DATASET.md)*
