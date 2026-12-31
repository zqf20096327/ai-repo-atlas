# galilai-group/stable-pretraining

⭐ 441 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/galilai-group/stable-pretraining) · [官网](https://galilai-group.github.io/stable-pretraining/) · 组织维护

**自监督学习预训练研究库：换目标函数，保留训练评估流程**

面向研究者的自监督学习库，构建在 PyTorch Lightning 之上。用户只需定义返回 dict 的 forward 函数即可替换 SSL 目标（SimCLR、DINO、MAE、BYOL、VICReg、LeJEPA 等），训练、评估、探针与断点管理保持不变。提供 OnlineProbe/OnlineKNN/RankMe 等在线评估回调、Manager 断点续训与本地实验注册、GPU 批量数据增强，以及实验性的 JAX/Flax-NNX 后端（含 SLURM 与多 GPU SPMD 支持）。依赖 PyTorch、Lightning、HuggingFace、TorchMetrics 等第三方库。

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

- 替换 forward 函数即切换 SSL 目标，训练/评估/断点流程复用
- OnlineProbe、OnlineKNN、RankMe、LiDAR 等在线表征评估回调
- GPU 侧批量增强与 Manager 断点续训、本地实验注册
- 实验性 JAX/Flax-NNX 后端，含多 GPU 与 bf16 支持

## 适用场景

- 对比实现多种自监督学习方法做研究实验
- 在大规模分布式环境预训练基础模型或世界模型
- 训练过程中实时监测表征质量与维度坍缩

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: `stable-pretraining` helps researchers compare and customize self-supervised
> L33: To reach flexibility, scalability and stability, we rely on battle-tested third party libraries: `PyTorch`, `Lightn
> L72: 2. `Module(forward=spt.forward.simclr, ...)` computes embeddings and the loss.

## 星数曲线

```mermaid
xychart-beta
    title "galilai-group/stable-pretraining 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 348 --> 449
    line [356, 357, 359, 361, 362, 364, 363, 364, 365, 372, 373, 385, 412, 414, 415, 416, 417, 441]
```

2026-12-01 356 → 2026-12-31 441（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `12e345313520` · [字段定义](../../DATASET.md)*
