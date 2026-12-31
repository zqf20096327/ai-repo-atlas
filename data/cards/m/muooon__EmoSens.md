# muooon/EmoSens

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/muooon/EmoSens) · 个人维护

**基于损失值判断训练状态的自适应学习率调度器**

emoPulse 是 EmoSens 系列优化器中抽离出的独立调度模块，根据 loss 值判断训练状态并自动控制学习率：S/N 比下降时自动衰减到反向余弦退火，通过离群值过滤阻尼稳定收敛检测，支持标准 LRScheduler 兼容与按层学习率设置（per-param_group base LR 与 min/max 边界）。v5.0 重写代码库。README 注明 EmoSens 系列优化器已由 QPOLA 接续，并附引用说明。采用 Apache License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 loss 值自动判断收敛时机并触发反向余弦退火衰减
- 兼容标准 LRScheduler 与 per-param_group 学习率边界
- 离群值过滤阻尼机制提升基于 loss 的收敛检测可靠性
- 可从用户自定义因子计算自动衰减步长

## 适用场景

- 训练中自动调整学习率衰减时机而无需手动调参
- 收敛检测辅助防止过拟合
- 微调场景下的自动衰减控制

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L15: emoPulse is a dynamic scheduler; it judges the training state from the loss value, because loss is the main driver 
> L16: emoPulse (automatic LR control) isolates the control part of the EmoSens-family optimizer into a standalone module.

## 星数曲线

```mermaid
xychart-beta
    title "muooon/EmoSens 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-31"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-01 21 → 2026-12-31 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `aa6f081cc74e` · [字段定义](../../DATASET.md)*
