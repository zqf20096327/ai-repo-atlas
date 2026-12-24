# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究实现的 PyTorch 训练库**

lucidrains 维护的对比强化学习（Contrastive RL）PyTorch 实现，跟进 Eysenbach 等人 2022 年起的研究路线，RL 与自监督学习在同一算法中结合。提供 multi-horizon 折扣条件化、C-Slerp 正交转移 critic、双曲路标规划（H-Bisect）、时间距离正则化与 Safe-CRL 生存预测等扩展模块。通过 pip 安装，附 cartpole、lunar、迷宫、机器人导航等多个训练脚本，含立体视觉导航与人形机器人在公寓场景导航的实验配置。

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

- 多时域折扣条件化（Geometric Horizon Models）支持
- C-Slerp 正交转移与 H-Bisect 双曲路标规划
- Safe-CRL：基于 Gymnasium 成功信号的生存预测器与 hazard 屏障
- 附 phone-SLAM real2sim2real 机器人导航流程

## 适用场景

- 复现或研究对比强化学习论文方法
- 训练目标条件导航策略（迷宫、公寓场景）
- 在 Gymnasium 环境测试自监督 RL 表征学习

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L7: This is important not because of contrastive learning, but because it happens to be a special case where the RL and 
> L14: $ pip install contrastive-rl-pytorch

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c796055e2373` · [字段定义](../../DATASET.md)*
