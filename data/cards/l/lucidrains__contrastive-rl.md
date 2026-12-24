# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究的 PyTorch 实现库**

基于 PyTorch 的对比强化学习方法集合，跟随 Eysenbach 等人 2022 年起的对比 RL 研究路线，实现目标条件 RL 与自监督表示学习的统一训练器，并提供折扣条件多时域、C-Slerp 正交转移、H-Bisect 双曲路径规划、安全 RL 存活预测等扩展，附带 CartPole、Lunar、迷宫、立体视觉导航与人形技能编排等训练脚本。通过 pip 安装，训练脚本用 uv 运行。定位为研究性质的算法实现库。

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

- ContrastiveRLTrainer 目标条件 RL 训练器（pip 安装）
- 折扣条件多时域嵌入与 Geometric Horizon Models 支持
- C-Slerp 正交转移与 H-Bisect 双曲中点路径规划
- Safe-CRL：由 Gymnasium 成功信号训练的存活预测器

## 适用场景

- 复现或跟进对比 RL / 自监督 RL 研究论文
- 训练目标条件导航策略（迷宫、室内视觉导航）
- 探索双曲嵌入在规划与 RL 表示学习中的应用

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-16", "2026-12-24"]
    y-axis "stars" 73 --> 76
    line [75, 74, 75, 75]
```

2026-11-25 75 → 2026-12-24 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `55216a27612d` · [字段定义](../../DATASET.md)*
