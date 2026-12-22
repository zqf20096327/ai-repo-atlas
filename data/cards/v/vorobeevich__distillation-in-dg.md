# vorobeevich/distillation-in-dg

⭐ 19 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vorobeevich/distillation-in-dg) · [官网](https://www.ood-cv.org/2023/paper.html) · 个人维护

**ICCV 2023 论文复现：域偏移下权重平均知识蒸馏**

论文《Weight Averaging Improves Knowledge Distillation under Domain Shift》的官方实现，面向在域泛化（OOD-CV）场景下研究知识蒸馏的科研人员。提供基于 PyTorch 的训练脚本：先训练教师模型，再将教师蒸馏到学生模型，支持 PACS、Office-Home 数据集的按域留出训练与多域评估，通过 YAML 配置驱动，并集成 Weights & Biases 记录实验（支持离线模式）。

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

- 论文对应实现：权重平均改进域偏移下的知识蒸馏
- 教师训练与学生蒸馏两阶段流程，通过 run_id 关联 checkpoint
- 支持 PACS 与 Office-Home 数据集及多留出域评估
- 集成 Weights & Biases，支持离线日志

## 适用场景

- 复现 ICCV 2023 OOD-CV Workshop 论文的蒸馏实验
- 在 PACS/Office-Home 上做域泛化蒸馏基线
- 扩展研究权重平均与知识蒸馏的组合

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Implementation of Weight Averaging Improves Knowledge Distillation under Domain Shift (ICCV 2023 OOD-CV Workshop).
> L19: For GPU training, check that the PyTorch build supports your CUDA version.
> L32: The example below holds out the PACS photo domain. Set `wandb_entity` and `wandb_project` in the configuration file

## 星数曲线

```mermaid
xychart-beta
    title "vorobeevich/distillation-in-dg 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-21 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `47133617e36e` · [字段定义](../../DATASET.md)*
