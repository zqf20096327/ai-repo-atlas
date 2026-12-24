# muooon/EmoSens

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/muooon/EmoSens) · 个人维护

**情绪机制驱动的深度学习优化器与 LR 调度器**

emoPulse 是从 EmoSens 优化器家族中抽离的独立动态调度模块，依据 loss 值判断训练状态并自动控制学习率；机制上采用两级阻尼（如 dNR 微调与 c-est 尺度调整），并包含 SNR 下降检测后自动切换反余弦衰减、以及 loss 收敛检测的离群值过滤阻尼。README 声明 EmoSens 家族已由 QPOLA 优化器接续，仓库以 Apache-2.0 许可发布，并提供引用说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 loss 值判断训练状态并自动控制学习率
- SNR 下降时自动切换反余弦衰减（cooldw: 0.0 时启用）
- loss 收敛检测含离群值过滤阻尼机制
- 多 EMA 差异化经 tanh 非线性标量化的情绪机制设计

## 适用场景

- 深度学习训练中替代固定学习率调度策略
- 微调场景下做学习率的自动阻尼控制
- 希望依据 loss 状态自动衰减学习率的训练流程

## 场景标签

 · 领域:机器学习/优化算法

## 证据(README 行号)

> L13: emoPulse is a dynamic scheduler; it judges the training state from the loss value, because loss is the main driver 
> L59: emo-based is an “emotion-driven” approach not found in existing optimizers. By building each sensor around an “emot

## 星数曲线

```mermaid
xychart-beta
    title "muooon/EmoSens 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-24"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-25 21 → 2026-12-24 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6d9ac2a4b413` · [字段定义](../../DATASET.md)*
