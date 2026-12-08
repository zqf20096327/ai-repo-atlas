# lucidrains/x-evolution

⭐ 54 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/lucidrains/x-evolution) · 个人维护

**基于 PyTorch 的进化算法实现库（ES/CMA-ES）**

以 Python 库形式提供多种进化算法实现，从进化策略（EvoStrategy）起步，包含低秩适配器上的全协方差 CMA-ES 与 LM-MA-ES 变体。提供 Anchored Weight Decay 机制缓解持续微调预训练模型时的灾难性遗忘，支持通过 accelerate/torchrun 做多进程分布式训练，附 LunarLander 训练脚本与双足机器人步态 sim-to-real 训练示例。面向研究者与开发者，用于黑盒优化与模型微调。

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

- 提供 EvoStrategy 与 CMAEvoStrategy 两种策略实现
- 低秩适配器上的 CMA-ES，(m,n) 权重降至 r*(m+n) 维
- Anchored Weight Decay 减缓微调时遗忘旧能力
- 支持 accelerate 与 torchrun 多进程分布式运行

## 适用场景

- 对量化 LLM 做低精度进化策略微调
- 在 LunarLander 等环境跑进化策略强化学习实验
- 为双足机器人从头训练行走步态
- 做无反向传播的模型训练研究

## 场景标签

`微调` `强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Implementation of various evolutionary algorithms, starting with evolutionary strategies
> L16: import torch
> L37: `CMAEvoStrategy` implements full-covariance CMA-ES over a low-rank adapter, so an `(m, n)` weight costs `r * (m + n

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/x-evolution 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 52 --> 56
    line [53, 54, 55, 54, 54]
```

2026-11-08 53 → 2026-12-08 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c626c92e29bf` · [字段定义](../../DATASET.md)*
