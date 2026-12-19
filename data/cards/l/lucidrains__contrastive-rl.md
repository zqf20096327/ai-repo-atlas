# lucidrains/contrastive-rl

⭐ 75 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lucidrains/contrastive-rl) · 个人维护

**科研用对比强化学习算法的 PyTorch 实现库**

lucidrains 对 Eysenbach 等人 2022 年起对比强化学习研究线的 PyTorch 实现，提供 ContrastiveRLTrainer 训练器，目标条件策略可直接产出动作/导航结果。实现多条扩展：折扣因子多时间尺度条件化（Geometric Horizon Models）、正交转移 critic（C-Slerp）、时间距离正则化、基于 Gymnasium 存活信号的安全 CRL；附 CartPole/LunarLander 训练脚本及微duck 公寓立体视觉导航、phone-SLAM real2sim2real 实验。以 PyPI 包发布，实验用 uv 运行脚本。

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

- 折扣因子条件化实现多时间尺度学习（Geometric Horizon Models）
- Cayley 参数化正交转移 critic 与 ChronoSRL 时间正则化
- 安全 CRL：由 Gymnasium 成功/截断信号训练存活预测器
- 包含立体视觉导航与 phone-SLAM real2sim2real 实验

## 适用场景

- 复现对比 RL 相关论文的实验
- 训练目标条件导航/控制策略
- 研究 RL 与自监督表征学习的结合

## 场景标签

`科研工具` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L7: This is important not because of contrastive learning, but because it happens to be a special case where the RL and 
> L21: from contrastive_rl_pytorch import ContrastiveRLTrainer

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/contrastive-rl 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-16", "2026-12-19"]
    y-axis "stars" 73 --> 76
    line [75, 74, 75, 75]
```

2026-11-20 75 → 2026-12-19 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `52c6d25ef02e` · [字段定义](../../DATASET.md)*
