# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**面向研究者的对比强化学习 PyTorch 实现库**

实现 Eysenbach 等人 2022 年起的对比强化学习研究路线的 PyTorch 训练库：提供 ContrastiveRLTrainer 训练器，支持多时间尺度 discount conditioning、正交转移 critic（C-Slerp）、时间距离正则化与基于 Gymnasium 存活信号的 safe CRL，附带 cartpole、lunar、公寓导航等训练脚本，可直接用 uv 运行实验，并附 20 余篇相关论文引用。以 pip 包发布，面向复现与跟进该研究线的使用者。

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

- 提供 ContrastiveRLTrainer 及多个扩展 critic（正交转移/时间正则/安全存活预测）
- pip 发布 contrastive-rl-pytorch，uv 运行训练脚本
- 支持多时间尺度 discount conditioning 与连续/离散控制示例
- 附 20 余篇相关论文的 BibTeX 引用

## 适用场景

- 复现对比强化学习相关论文实验
- 在 cartpole/lunar 等环境上跑 goal-conditioned RL 基线
- 研究 RL 与自监督表征统一的机制

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: This is important not because of contrastive learning, but because it happens to be a special case where the RL and 
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-16", "2026-12-17"]
    y-axis "stars" 73 --> 76
    line [75, 74, 75, 75]
```

2026-11-18 75 → 2026-12-17 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bd83e474ec0e` · [字段定义](../../DATASET.md)*
