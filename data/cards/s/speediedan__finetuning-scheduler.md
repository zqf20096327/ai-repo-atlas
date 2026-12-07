# speediedan/finetuning-scheduler

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/speediedan/finetuning-scheduler) · [官网](https://finetuning-scheduler.readthedocs.io) · 个人维护

**给 PyTorch Lightning 用户提供多阶段微调调度扩展**

以 Lightning callback 形式提供的微调调度扩展（FTS）：通过显式或正则的参数选择定义分阶段解冻计划，逐阶段对微调施加早停并自动恢复最优 checkpoint；支持阶段累积解冻、实验性 refreeze/restore 的 PyTorch 原生 API，以及统一/独立 Lightning 导入的切换工具。默认依赖 lightning 包，可切换到独立 pytorch-lightning；版本与 PyTorch 小版本对齐，官方支持最近 4 个 PyTorch 小版本。面向进行迁移学习与基础模型实验的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 显式/正则参数选择的灵活多阶段微调调度
- 逐阶段早停并自动恢复最优 checkpoint
- 实验性 PyTorch 原生 API 支持 refreeze/restore 的实验阶段编排
- CLI 工具在 unified 与 standalone Lightning 导入间切换

## 适用场景

- 为 SuperGLUE 等迁移学习任务设计分阶段微调方案
- 对预训练模型做细粒度的行为实验
- 在多 GPU/FSDP 环境下运行调度式微调

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L1: **A PyTorch Lightning extension that enhances model experimentation with flexible, multi-phase schedules.**
> L24: - an experimental PyTorch API (TuningScheduler) that brings the same schedules to a plain PyTorch training loop, wi
> L129: trainer = L.Trainer(callbacks=[FinetuningScheduler()])

## 星数曲线

```mermaid
xychart-beta
    title "speediedan/finetuning-scheduler 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 67 --> 70
    line [69, 68, 68]
```

2026-11-07 69 → 2026-12-07 68（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f9348010dfb6` · [字段定义](../../DATASET.md)*
