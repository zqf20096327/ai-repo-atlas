# speediedan/finetuning-scheduler

⭐ 68 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/speediedan/finetuning-scheduler) · [官网](https://finetuning-scheduler.readthedocs.io) · 个人维护

**PyTorch Lightning 微调调度扩展：多阶段渐进解冻训练**

PyTorch Lightning 的回调扩展，按多阶段调度逐步解冻模型参数进行分层微调：支持正则或显式参数选择定义调度、隐式调度快速探索、按阶段早停并恢复最佳 checkpoint，以及将阶段作为实验 stage 的 refreeze/restore 机制。另提供实验性的纯 PyTorch API、CLI 与 notebook 教程，经 pip/uv 或源码安装，版本策略对齐 PyTorch 而非 Lightning。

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

- 灵活多阶段微调调度：正则/显式参数选择与隐式调度
- 按阶段早停驱动自动恢复各阶段最佳 checkpoint
- 阶段可作实验 stage：refreeze/restore 支持同一起点多条件实验
- 实验性纯 PyTorch API（无需 Lightning）与 CLI 导入模式切换工具

## 适用场景

- 对预训练模型做分层渐进解冻微调
- 微调实验中自动按阶段早停并回滚最佳权重
- 从同一初始状态并行比较多种微调方案

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L1: **A PyTorch Lightning extension that enhances model experimentation with flexible, multi-phase schedules.**
> L130: trainer = L.Trainer(callbacks=[FinetuningScheduler()])
> L24: - an experimental PyTorch API (TuningScheduler) that brings the same schedules to a plain PyTorch training loop, wi

## 星数曲线

```mermaid
xychart-beta
    title "speediedan/finetuning-scheduler 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-12-02"]
    y-axis "stars" 67 --> 70
    line [69, 68, 68]
```

2026-10-30 69 → 2026-12-02 68（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5501c03a6efe` · [字段定义](../../DATASET.md)*
