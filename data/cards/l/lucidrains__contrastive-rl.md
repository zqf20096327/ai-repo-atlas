# lucidrains/contrastive-rl

⭐ 74 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**面向研究者的对比强化学习 PyTorch 实现**

基于 Eysenbach 等人 2022 年起系列研究的 PyTorch 实现，将对比学习作为目标条件强化学习训练表征。提供 ContrastiveRLTrainer 训练器，支持折扣条件化的多时间尺度学习、Cayley 参数化正交转移 critic、时间距离正则化等扩展，附 CartPole 与连续控制 LunarLander 快速测试脚本。以 pip 包发布，引用 18 篇相关论文。面向复现该研究方向的研究者。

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

- 提供 ContrastiveRLTrainer 训练器与多时间尺度折扣条件化
- 支持正交转移 critic（C-Slerp）与时间距离正则化扩展
- 提供 CartPole/LunarLander 快速测试脚本
- 附 18 篇相关研究的 bibtex 引用

## 适用场景

- 复现对比强化学习相关论文的实验
- 研究 RL 与自监督表征学习的结合
- 在 CartPole 等控制环境验证目标条件 RL 算法

## 场景标签

`强化学习` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer
> L28: You can condition both the critic and actor on discount factor $\gamma$ to learn across multiple timescales simulta

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-26", "2026-12-11"]
    y-axis "stars" 73 --> 76
    line [74, 75, 74, 74]
```

2026-11-12 74 → 2026-12-11 74（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `dcee33fa5126` · [字段定义](../../DATASET.md)*
