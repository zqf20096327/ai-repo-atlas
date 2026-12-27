# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究实现的 PyTorch 库**

跟进 Eysenbach 等人 2022 年起的对比强化学习研究路线的 PyTorch 实现，将 RL 与自监督学习统一在同一算法中。提供多折扣因子条件化（Geometric Horizon Models）、正交转移 critic（C-Slerp）、双曲路标规划（H-Bisect）、时间距离正则化、1-step ceiling 辅助损失与安全 CRL 生存预测等模块。附 cartpole、lunar、迷宫、公寓导航、人形机器人多层导航及 phone-SLAM real2sim2real 训练脚本，通过 uv 运行示例。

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

- 多折扣因子条件化与 3 特征折扣嵌入（multi-horizon）
- C-Slerp 正交转移 critic 与 H-Bisect 双曲路标规划
- Safe-CRL 生存预测器与 4 头分解安全 critic
- 提供 Gymnasium 环境与人形/室内导航训练脚本

## 适用场景

- 复现对比强化学习相关论文实验
- 研究目标条件 RL 的表征学习机制
- 训练室内导航与避障控制策略
- 探索 real2sim2real 的机器人导航流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-28 74 → 2026-12-27 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4c783420b6fa` · [字段定义](../../DATASET.md)*
