# galilai-group/stable-pretraining

⭐ 414 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/galilai-group/stable-pretraining) · [官网](https://galilai-group.github.io/stable-pretraining/) · 组织维护

**研究者用 PyTorch 自监督预训练库：换目标函数不改训练管线**

面向研究人员的自监督学习库，构建在 PyTorch Lightning 之上：用户只需定义返回 dict 的 forward 函数即可替换 SSL 目标（SimCLR、DINO、MAE、BYOL、VICReg、DIET、LeJEPA 等），训练、评估与 checkpointing 管线保持不变。内置在线探针（OnlineProbe、OnlineKNN）、表示诊断（RankMe、LiDAR）、断点续训与本地实验注册表；提供实验性 JAX/Flax-NNX 后端（opt-in）、GPU 批量增强与 SLURM 抢占恢复支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只定义 forward 函数即可更换 SSL 目标，复用训练/评估/checkpoint 管线
- 在线探针与表示诊断回调（OnlineProbe/OnlineKNN/RankMe/LiDAR）
- 实验性 JAX/Flax-NNX 后端，带 torch↔JAX 数值一致性回归测试
- GPU 侧批量增强（kornia）提升多视图吞吐

## 适用场景

- 对比多种自监督学习方法在同一数据管线下的表现
- 自定义对比学习目标函数并复用 checkpoint 与评估组件
- 在 SLURM 集群上管理可恢复的预训练实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: `stable-pretraining` helps researchers compare and customize self-supervised
> L26: The method catalog includes SimCLR, DINO, MAE, BYOL, VICReg, DIET, LeJEPA,

## 星数曲线

```mermaid
xychart-beta
    title "galilai-group/stable-pretraining 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 348 --> 420
    line [354, 355, 356, 357, 359, 361, 362, 364, 363, 364, 365, 372, 373, 385, 412, 414]
```

2026-11-25 354 → 2026-12-24 414（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f5334cfe352b` · [字段定义](../../DATASET.md)*
