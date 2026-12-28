# galilai-group/stable-pretraining

⭐ 417 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/galilai-group/stable-pretraining) · [官网](https://galilai-group.github.io/stable-pretraining/) · 组织维护

**面向研究者的自监督预训练库：换目标不改训练管线**

基于 PyTorch Lightning 的自监督学习框架，研究者通过替换一个返回 dict 的 forward 函数即可切换 SimCLR、DINO、MAE、BYOL、VICReg 等预训练目标，训练、评估与 checkpoint 逻辑保持不变。提供 OnlineProbe/OnlineKNN 等在线探针与 RankMe/LiDAR 表征诊断回调，Manager 负责断点续训与本地实验注册；另有实验性 JAX/Flax-NNX 后端（opt-in），支持 SLURM 断点重排队、GPU 批量增强与多 GPU 数据并行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅需定义 forward 函数即可替换 SSL 目标，训练/评估/checkpoint 管线复用
- 在线探针与表征诊断回调（OnlineProbe、OnlineKNN、RankMe、LiDAR、CLIPZeroShot 等）
- 实验性 JAX/Flax-NNX 后端，多 GPU 仅需 data_parallel=True 一个参数
- GPU 侧批量增强（kornia + on_after_batch_transfer）提升吞吐

## 适用场景

- 对比多种自监督学习方法在同一训练管线下的表现
- 为自定义 SSL 目标快速搭建含在线评估的训练流程
- 在 SLURM 集群上管理大规模预训练实验的断点与恢复
- 在 GPU 上批量执行多视图数据增强以提升训练吞吐

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: `stable-pretraining` helps researchers compare and customize self-supervised
> L33: To reach flexibility, scalability and stability, we rely on battle-tested third party libraries: `PyTorch`, `Lightn

## 星数曲线

```mermaid
xychart-beta
    title "galilai-group/stable-pretraining 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 349 --> 423
    line [355, 356, 357, 359, 361, 362, 364, 363, 364, 365, 372, 373, 385, 412, 414, 415, 416, 417, 417]
```

2026-11-29 355 → 2026-12-28 417（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8cd7fb9f0f03` · [字段定义](../../DATASET.md)*
