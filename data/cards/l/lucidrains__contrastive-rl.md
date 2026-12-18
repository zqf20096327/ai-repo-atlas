# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**研究者的对比强化学习 PyTorch 实现库**

lucidrains 维护的 PyTorch 研究代码库，跟随 Eysenbach 等人 2022 年起的目标条件对比强化学习研究线。提供 pip 包 contrastive-rl-pytorch 与 ContrastiveRLTrainer 训练器，实现多时间尺度折扣条件、正交转移 critic（C-Slerp）、时间距离正则化、安全 CRL 生存预测等模块，附 CartPole、LunarLander、双目视觉导航训练脚本，用 uv 运行测试。面向研究者复现与实验，引用文献达 20 余篇。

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

- 提供 ContrastiveRLTrainer 训练器与多模块扩展实现
- 支持多时间尺度折扣条件（Geometric Horizon Models）
- 安全 CRL：生存预测器与 survival-mass 加权 InfoNCE
- 附 train_cartpole/train_lunar/train_microduck_apartment 等训练脚本

## 适用场景

- 复现对比强化学习论文实验
- 研究目标条件 RL 的表示学习机制
- 测试安全约束下的目标到达策略
- 进行双目视觉导航类强化学习实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L14: $ pip install contrastive-rl-pytorch
> L20: import torch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-16", "2026-12-18"]
    y-axis "stars" 73 --> 76
    line [75, 74, 75, 75]
```

2026-11-19 75 → 2026-12-18 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `48e6f4c178eb` · [字段定义](../../DATASET.md)*
