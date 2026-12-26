# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**研究者复现对比强化学习方法的 PyTorch 训练库**

lucidrains 维护的 PyTorch 库，跟进 Eysenbach 等人 2022 年起开启的对比强化学习研究方向。除基础 ContrastiveRLTrainer 外，还实现折扣条件化（多时间尺度）、正交转移 critic（C-Slerp）、双曲路标规划（H-Bisect）、时间距离正则与安全 CRL（生存预测器）等扩展，附带 CartPole、Lunar、迷宫、公寓导航、人形机器人导航及 phone-SLAM real2sim2real 等训练脚本与实验。通过 pip 安装，训练脚本用 uv 运行，依赖 torch。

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

- 提供 ContrastiveRLTrainer 及多时间尺度折扣条件化（Geometric Horizon Models）
- 支持 C-Slerp 正交转移、H-Bisect 双曲路标规划等表示学习扩展
- 安全 CRL：基于 Gymnasium success/truncated 信号训练生存预测器
- 附带 stereo 视觉导航、人形机器人导航与 phone-SLAM real2sim2real 实验脚本

## 适用场景

- 复现或跟进对比强化学习相关论文方法
- 训练目标导向 RL 策略做导航与控制任务
- 在 Gymnasium 环境中试验安全 RL 与多时间尺度目标采样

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
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-27 74 → 2026-12-26 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88e5ddb54718` · [字段定义](../../DATASET.md)*
