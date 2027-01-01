# lucidrains/SAC-pytorch

⭐ 72 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lucidrains/SAC-pytorch) · 个人维护

**PyTorch 实现的 Soft Actor-Critic 及多种改进算法库**

以 PyTorch 实现强化学习算法 Soft Actor Critic（SAC），并集成多项论文改进：Soft Mellowmax 单 critic 插值、DAMPER 回报优先梯度控制、按 horizon 分组的 critic 集成与归一化 actor 更新。以 Python 包形式提供，附 LunarLander 训练脚本，可用 uv 直接运行玩具训练；README 主体为算法使用示例与 25 篇参考文献的 BibTeX 引文。面向需要使用或研究 SAC 类连续控制算法的开发者与科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 实现 Soft Actor Critic 算法
- 支持 Soft Mellowmax 算子（仅单 critic 时）
- 支持 DAMPER 回报优先梯度控制
- 支持 Horizon Split 多 horizon critic 集成

## 适用场景

- 训练连续动作空间的强化学习智能体
- 复现或对比 SAC 及其改进论文的算法效果
- 在机器人控制类任务中做模型-free RL 实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L1: ## SAC (Soft Actor Critic) - Pytorch
> L3: Implementation of Soft Actor Critic and some of its improvements in Pytorch. Interest comes from watching this lectu
> L20: Single-critic soft mellowmax (Gan et al.) smoothly interpolates between the mean and the min across reward lanes. I

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SAC-pytorch 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-01"]
    y-axis "stars" 71 --> 74
    line [73, 72, 72]
```

2026-12-03 73 → 2027-01-01 72（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2eecac579574` · [字段定义](../../DATASET.md)*
