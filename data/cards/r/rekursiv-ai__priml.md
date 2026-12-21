# rekursiv-ai/priml

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/rekursiv-ai/priml) · [官网](https://rekursiv.ai) · 组织维护

**面向 ML 研究者的类型化训练实验构件库**

提供组合式模型定义、优化器、损失函数、指标、数据管线与训练循环等构件，用于搭建与对比 ML 训练实验。核心机制包括：trace 模型自动统计计算成本（flops/bytes/intensity）、检查设备放置并在错置时报错、按 roofline 计算利用率与占用率，以及对 DataParallel/FullySharded 等并行策略的成本定价（部分策略未支持）。以 Python 包分发，要求 Python 3.12+，模块通过 open keyword 参数向下传递配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 trace 自动统计计算成本与强度，无需手写成本表
- 设备放置检查并在张量错置时抛出 MixedDeviceError
- 按 roofline knee 计算利用率与 occupancy，支持 dynamic 符号成本公式
- 对多种并行策略（FSDP 等）按 rank 定价通信与显存

## 适用场景

- 为训练实验搭建可配置的模型与训练循环并做 A/B 对比
- 在选定并行策略前估算每步的计算、通信与显存成本
- 检查模型前向/反向的张量设备放置是否正确

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L9: ML building blocks for training experiments.
> L26: - **train** -- the training loop and experiment scaffolding.

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/priml 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-22 55 → 2026-12-21 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c4c75d14e5e` · [字段定义](../../DATASET.md)*
