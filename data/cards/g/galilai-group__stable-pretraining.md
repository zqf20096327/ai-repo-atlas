# galilai-group/stable-pretraining

⭐ 412 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/galilai-group/stable-pretraining) · [官网](https://galilai-group.github.io/stable-pretraining/) · 组织维护

**研究者在 PyTorch Lightning 上比较与定制自监督预训练方法的库**

面向研究人员的自监督学习库，构建于 PyTorch、Lightning、HuggingFace、TorchMetrics 等依赖之上：用户只需定义返回 dict 的 forward 函数即可替换 SSL 目标（SimCLR、DINO、MAE、BYOL、VICReg、LeJEPA 等），保留训练、评估与 checkpoint 流程；提供 OnlineProbe、OnlineKNN、RankMe 等在线评估回调，以及 Manager 负责断点续训与本地实验注册表。支持 GPU 端批量化数据增强，另有 opt-in 的实验性 JAX/Flax-NNX 后端。方法目录中 DINO/MAE 等在 JAX 路径尚未实现。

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

- 只定义 forward 函数即可替换 SSL 目标，训练/评估/断点流程保持不变
- 在线探针与表征诊断回调（OnlineProbe/OnlineKNN/RankMe/LiDAR 等）
- GPU 端批量化增强（kornia + on_after_batch_transfer）以缓解 CPU DataLoader 瓶颈
- 实验性 JAX/Flax-NNX 后端，opt-in 且与 torch 路径有数值一致性回归测试

## 适用场景

- 在同一训练框架下对比多种自监督学习方法的表征质量
- 为自己的 SSL 目标函数接入现成的 checkpoint、在线评估与日志设施
- 在多 GPU/SLURM 环境下运行大规模自监督预训练实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: `stable-pretraining` helps researchers compare and customize self-supervised
> L26: The method catalog includes SimCLR, DINO, MAE, BYOL, VICReg, LeJEPA, and more.
> L33: To reach flexibility, scalability and stability, we rely on battle-tested third party libraries: `PyTorch`, `Lightn

## 星数曲线

```mermaid
xychart-beta
    title "galilai-group/stable-pretraining 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 346 --> 418
    line [352, 354, 355, 356, 357, 359, 361, 362, 364, 363, 364, 365, 372, 373, 385, 412]
```

2026-11-24 352 → 2026-12-23 412（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `75202ee932f1` · [字段定义](../../DATASET.md)*
