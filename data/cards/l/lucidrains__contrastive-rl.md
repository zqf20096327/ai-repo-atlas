# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**对比强化学习研究线的 PyTorch 训练器实现**

lucidrains 维护的对比强化学习（Contrastive RL）PyTorch 实现，面向跟踪 Eysenbach 等人 2022 年起的自监督目标条件 RL 研究线，在该设置下 RL 与 SSL 算法合为一体。包内提供 ContrastiveRLTrainer 训练器及多种扩展模块：折扣条件化的多时间尺度（Geometric Horizon Models）、Cayley 参数化正交转移 critic（C-Slerp）、双曲嵌入路径规划（H-Bisect）、时间距离正则化与基于存活预测的安全 CRL。附带 cartpole、lunar 等训练脚本，以及立体视觉导航与 phone-SLAM real2sim2real 实验配置。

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
- Cayley 参数化正交转移 critic（C-Slerp）与双曲中点规划（H-Bisect）扩展
- 基于 Gymnasium 存活信号的安全 CRL 与 InfoNCE 质量加权选项
- 附 phone-SLAM 管线：VGGT+TTT 生成布局用于 real2sim2real 导航

## 适用场景

- 在 Gymnasium 环境（cartpole/lunar）复现目标条件自监督 RL 实验
- 研究多时间尺度、正交转移或双曲嵌入下的 RL 表示学习
- 搭建仅凭视觉的模拟到真实机器人导航实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: For following a new line of research that started in 2022 from Eysenbach et al.
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5fbe6c054bfc` · [字段定义](../../DATASET.md)*
