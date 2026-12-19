# lucidrains/x-ppo

⭐ 134 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/lucidrains/x-ppo) · 个人维护

**研究者在 PyTorch 中实现并组合多种 PPO 变体的强化学习库**

lucidrains 维护的 PyTorch 强化学习实现库，围绕 PPO 提供多种 actor loss 变体（PPO/SPO/HPO）、序列级 loss（GSPO 式轨迹比率裁剪）、GAE 优势估计（含有限时间修正与 Semi-Markov 变体）、多 critic 分组优势组合、水平线拆分/多通道损失，以及不依赖环境的 DAgger 蒸馏模块。安装后可直接作为 Python 库导入，也附带 train.py、序列级、MuJoCo Walker、微电网等端到端示例脚本。作者声明 phasic 部分已移除且仓库将更名。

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

- 提供 ppo/spo/hpo 三种 actor loss 及序列级（轨迹级）裁剪变体
- GAE 优势估计含有限时间修正、Semi-Markov 变体与 gymnasium 信号支持
- 多 critic 分组优势组合与水平线拆分/多通道损失
- DaggerDistiller 支持任意动作空间、repa 表示对齐与 KL/MSE 目标的教师蒸馏

## 适用场景

- 训练和对比 PPO 及其变体的策略梯度算法
- 在 gymnasium/MuJoCo 环境中跑强化学习基准实验
- 将已有教师策略蒸馏到任意学生网络

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: An implementation of PPO with recent random improvements
> L76: `train_sequence_wise.py` is an end-to-end example - full-episode rollouts, z-scored cumulative rewards, sequence ra

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/x-ppo 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-10", "2026-12-19"]
    y-axis "stars" 129 --> 135
    line [130, 131, 132, 133, 134, 134]
```

2026-11-20 130 → 2026-12-19 134（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70eafbb3d853` · [字段定义](../../DATASET.md)*
