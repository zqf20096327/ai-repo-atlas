# lucidrains/contrastive-rl

⭐ 74 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究论文实现的 PyTorch 库**

跟随 Eysenbach 等人 2022 年起的研究线，将对比学习作为目标条件强化学习实现的 PyTorch 训练库。支持折扣因子条件化（multi-horizon/Geometric Horizon Models）、Cayley 参数化正交转移 critic（C-Slerp）、以及 ChronoSRL 的时间距离正则化。提供 CartPole 与连续控制（lunar）示例训练脚本，可通过 uv 运行快速测试。README 以 14 篇引用文献记录所复现的研究脉络，未包含基准评测数据或部署说明。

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

- 实现对比学习作为目标条件强化学习的训练器 ContrastiveRLTrainer
- 支持折扣因子条件化以同时学习多个时间尺度
- 提供正交转移 critic（C-Slerp）与时间距离正则化选项
- 附带 CartPole 与连续控制训练脚本可快速运行

## 适用场景

- 复现对比强化学习相关论文的实验
- 研究 RL 与自监督表征结合的机制
- 在 CartPole 等控制环境上试验目标到达策略

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L14: $ pip install contrastive-rl-pytorch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-29"]
    y-axis "stars" 72 --> 76
    line [73, 74, 73, 74, 75, 74, 74]
```

2026-10-27 73 → 2026-11-29 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `790f8fea9c2b` · [字段定义](../../DATASET.md)*
