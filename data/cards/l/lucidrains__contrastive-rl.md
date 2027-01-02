# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究实现的 PyTorch 库，供科研复现与实验**

lucidrains 维护的对比强化学习（CRL）研究线实现，基于 2022 年 Eysenbach 等人的研究。以 pip 包 contrastive-rl-pytorch 提供 ContrastiveRLTrainer 等训练器，支持多时间尺度折扣条件化、正交转移 critic（C-Slerp）、双曲路径规划（H-Bisect）、时间距离正则化、1-step ceiling 与 goal-anchored Bellman 变体，以及结合生存预测器的 Safe-CRL。附带 cartpole、lunar、迷宫及人形机器人公寓/校园导航等多个训练脚本与实验。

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

- pip 安装的 ContrastiveRLTrainer 训练器与多时间尺度折扣条件化
- C-Slerp 正交转移 critic 与 H-Bisect 双曲路径规划
- Safe-CRL：基于 Gymnasium info 信号训练生存预测器并参与策略提取
- 附带 cartpole、lunar、迷宫及 Asimov-1 人形导航等训练脚本

## 适用场景

- 复现对比强化学习相关论文方法
- 在 Gymnasium 控制任务上训练目标导向策略
- 研究多时间尺度折扣条件化与双曲嵌入的 critic 设计
- 在仿真中实验人形机器人导航与安全约束 RL

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: $ pip install contrastive-rl-pytorch
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer
> L89: Following Li et al., attach a survival predictor $Z_\psi$ trained from Gymnasium's `info['success']` / `info['is_su

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-12-04 74 → 2027-01-02 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0aa8b5915e6f` · [字段定义](../../DATASET.md)*
