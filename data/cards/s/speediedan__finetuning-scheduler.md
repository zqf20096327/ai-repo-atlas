# speediedan/finetuning-scheduler

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/speediedan/finetuning-scheduler) · [官网](https://finetuning-scheduler.readthedocs.io) · 个人维护

**PyTorch Lightning 扩展：用多阶段调度灵活微调模型**

以 Lightning 回调形式提供的微调调度器，支持显式/正则参数选择与隐式调度来分阶段解冻模型参数；每阶段按早停准则自动恢复最优 checkpoint，并支持早停与手动 epoch 的阶段转换组合。另提供实验性纯 PyTorch API（TuningScheduler）用于无 Lightning 的训练循环，阶段可作实验 stage（refreeze/restore）。安装依赖 uv，默认依赖 lightning 包，可切换为 standalone pytorch-lightning。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 显式/正则/隐式三种微调调度参数选择方式
- 每阶段基于早停准则自动恢复最优 checkpoint
- 实验性 PyTorch API 支持无 Lightning 训练循环与阶段 stage（refreeze/restore）
- CLI 在 lightning 统一与 standalone 导入模式间切换

## 适用场景

- 分层分阶段微调基础模型以探索性能与行为
- 为一个起点运行多组实验条件对比
- SuperGLUE 等迁移学习任务的调度式微调教程实验

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L1: **A PyTorch Lightning extension that enhances model experimentation with flexible, multi-phase schedules.**
> L24: - an experimental PyTorch API (TuningScheduler) that brings the same schedules to a plain PyTorch training loop, wi

## 星数曲线

```mermaid
xychart-beta
    title "speediedan/finetuning-scheduler 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-11-12 68 → 2026-12-11 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1209da98c19f` · [字段定义](../../DATASET.md)*
