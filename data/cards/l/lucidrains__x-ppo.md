# lucidrains/x-ppo

⭐ 133 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/lucidrains/x-ppo) · 个人维护

**面向强化学习研究者的 PyTorch PPO 算法实现库**

以 PyTorch 实现 PPO 及多项近期改进的 Python 库：提供 PPO/SPO/HPO actor loss、GSPO 序列级 loss、clipped value loss、GAE 与 Semi-Markov GAE 优势估计、multi-critic 优势组合，以及可将任意 teacher 蒸馏到任意 student 的 DAgger 模块（支持复合动作空间与 repa 对齐）。附 train.py 与 train_sequence_wise.py 端到端示例，兼容 gymnasium 环境信号。README 说明 phasic 部分已移除。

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

- 提供 ppo/spo/hpo 三种 actor loss 及序列级 GSPO loss
- calc_gae 支持 gymnasium 的 terminated/truncated 信号与 Semi-Markov GAE
- DaggerDistiller 单模块实现 teacher→student 蒸馏，支持复合动作空间
- multi-critic 按奖励组分别归一化优势后组合

## 适用场景

- 训练 CartPole 等 gymnasium 环境的策略梯度智能体
- 将已训练的教师策略蒸馏到学生网络
- 在 LLM/序列任务上按轨迹级比率做策略优化实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: An implementation of PPO with recent random improvements
> L39: import torch
> L104: For gymnasium environments, pass `terminated` and `truncated` directly and let `calc_gae` derive the masks - boots

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/x-ppo 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-05"]
    y-axis "stars" 128 --> 134
    line [129, 130, 129, 130, 131, 132, 133, 133]
```

2026-11-02 129 → 2026-12-05 133（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c19751587b5b` · [字段定义](../../DATASET.md)*
