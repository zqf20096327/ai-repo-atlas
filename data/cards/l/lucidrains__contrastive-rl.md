# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究实现的 PyTorch 库：训练目标可达策略**

lucidrains 维护的 Contrastive RL 系列研究的 PyTorch 训练器实现，跟随 Eysenbach et al. 2022 起的目标条件强化学习研究线。提供 ContrastiveRLTrainer 训练器与多个扩展模块：multi-horizon discount 条件化、C-Slerp 正交转移 critic、双曲空间 H-Bisect 路径规划、ChronoSRL 时间距离正则化、基于存活预测的安全 CRL。附 CartPole、LunarLander、迷宫导航、立体视觉公寓导航及 phone-SLAM real2sim2real 等训练脚本。面向 RL 研究者，以 pip 包分发，依赖 PyTorch。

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

- 提供 multi-horizon discount 条件化（Geometric Horizon Models）
- C-Slerp 正交转移 critic 与 H-Bisect 双曲路径规划
- 安全 CRL：基于 Gymnasium success 信号的存活预测器
- phone-SLAM real2sim2real 导航流程（VGGT + TTT）

## 适用场景

- 复现与跟进对比强化学习方向的论文结果
- 在 CartPole/LunarLander/迷宫环境中做目标可达训练实验
- 研究双曲表示与正交转移等表征设计对 RL 的影响
- 搭建视觉导航的 sim2real 实验流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer
> L75: Following Li et al., attach a survival predictor $Z_\psi$ trained from Gymnasium's `info['success']` / `info['is_su

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-16", "2026-12-22"]
    y-axis "stars" 73 --> 76
    line [75, 74, 75, 75]
```

2026-11-23 75 → 2026-12-22 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d54b0a19d563` · [字段定义](../../DATASET.md)*
