# muooon/EmoSens

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/muooon/EmoSens) · 个人维护

**基于损失值动态调度的自适应学习率调度器**

emoPulse 是从 EmoSens 系列优化器中独立出来的动态调度器模块，根据损失值判断训练状态并自动控制学习率，描述为两级阻尼机制；在检测到 SNR 下降（收敛时机）时自动切换到余弦衰减（cooldw: 0.0 时启用）。README 说明 EmoSens 系列已由 QPOLA（QPOLARIS）优化器接替，并链接作者的其他仓库（D-RNA、CosPar、CCSVD）。采用 Apache 2.0 许可，引用时可指向官方代码仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 根据损失值判断训练状态的动态调度器
- 检测到 SNR 下降时自动切换余弦衰减
- 由 EmoSens 系列优化器的控制部分独立而成的模块
- 多 EMA 传感器经非线性变换（tanh）标量化的"情绪机制"设计

## 适用场景

- 训练过程中按损失状态自动控制学习率
- 微调场景下作为动态调度器使用
- 希望调度器在收敛时机自动切换衰减策略

## 场景标签

 · 领域:深度学习训练工具

## 证据(README 行号)

> L12: emoPulse is a dynamic scheduler; it judges the training state from the loss value, because loss is the main driver 
> L13: emoPulse (automatic LR control) isolates the control part of the EmoSens-family optimizer into a standalone module.
> L19: The EmoSens-family optimizers have been succeeded by the QPOLA (QPOLARIS) optimizer.

## 星数曲线

```mermaid
xychart-beta
    title "muooon/EmoSens 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d4609c38719f` · [字段定义](../../DATASET.md)*
