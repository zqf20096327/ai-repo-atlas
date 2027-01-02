# HappyFox001/CleanJepa

⭐ 1,066 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HappyFox001/CleanJepa) · 个人维护 · 中文 README

**面向 ML 研究者的纯 PyTorch JEPA 与潜在世界模型库**

以 PyTorch 实现图像、视频、多模态 JEPA 及动作条件潜在世界模型（I-JEPA、V-JEPA、LeWM、LpWM、DINO-WM 等）。组件通过注册表与 YAML 预设组合，recipes 目录提供从上到下可读的训练与评估脚本，支持加载 Meta 官方预训练权重、torch.compile、BF16/FP8 与 DDP/FSDP2。面向 ML 研究者，定位为零框架膨胀、无隐藏 Trainer 类的精简实现。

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

- 支持一行 from_pretrained 加载 Meta I-JEPA、V-JEPA、V-JEPA 2、V-JEPA 2-AC 官方权重
- 编码器/掩码/预测器/目标/优化器经注册表与 YAML 预设组合
- 提供线性/kNN/Attentive/Dense 探针、检索与 CEM/MPPI 等规划器评估
- 支持 torch.compile、BF16/FP8、激活检查点与 DDP/FSDP2

## 适用场景

- 复现或研究 JEPA 系列自监督表示学习方法
- 训练动作条件潜在世界模型并测试规划算法
- 对预训练权重做线性探针、kNN 与检索评估

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  Readable, modular PyTorch framework for general representation JEPAs and latent world models.
> L21: - **Clean PyTorch core.** Readable models, maskers, optimizers (`Muon`, WSD), regularizers, planners, probes, and r
> L24: - **Official weights & scale.** One-line `from_pretrained` (including Meta I-JEPA, V-JEPA, V-JEPA 2, and V-JEPA 2-A

## 星数曲线

```mermaid
xychart-beta
    title "HappyFox001/CleanJepa 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 1154
    line [162, 280, 393, 442, 451, 460, 473, 446, 473, 489, 572, 638, 671, 691, 710, 733, 756, 778, 793, 811, 833, 860, 879, 963, 1022, 1064, 1064]
```

2026-12-04 162 → 2027-01-02 1,064（+902）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b767f59a0d9c` · [字段定义](../../DATASET.md)*
