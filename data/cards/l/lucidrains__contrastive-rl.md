# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**面向研究者的对比强化学习 PyTorch 实现**

lucidrains 对 Eysenbach 等人 2022 年起的对比强化学习（CRL）研究线的 PyTorch 实现，提供 ContrastiveRLTrainer 训练器。实现多水平折扣因子条件化（Geometric Horizon Models）、正交转移评论家（C-Slerp）、双曲路标规划（H-Bisect）、时间距离正则化、1-step ceiling 与目标锚定 Bellman 损失，以及基于 Gymnasium 成功信号的 Safe-CRL 生存预测。附 CartPole、Lunar、迷宫、双目视觉导航、人形机器人多楼层/园区导航与 phone-SLAM real2sim2real 等训练脚本。通过 pip 安装，示例用 uv 运行。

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

- 提供多水平折扣条件化、正交转移（C-Slerp）与双曲路标规划（H-Bisect）等评论家变体
- Safe-CRL：从 Gymnasium success/truncated 信号训练生存预测器并参与策略提取
- 附带双目视觉与人形机器人（Asimov-1）多场景导航训练脚本与实验结果数据
- 支持 phone-SLAM real2sim2real 流程（扫描布局内训练，零样本迁移）

## 适用场景

- 复现或跟进对比强化学习方向的论文研究
- 在 CartPole/LunarLander 等环境中快速试跑 CRL 训练
- 研究目标条件 RL 与自监督表示学习统一框架的实验
- 搭建视觉导航或人形机器人导航的基线训练流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L14: $ pip install contrastive-rl-pytorch
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-28"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-29 74 → 2026-12-28 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `27c46e7ec64c` · [字段定义](../../DATASET.md)*
