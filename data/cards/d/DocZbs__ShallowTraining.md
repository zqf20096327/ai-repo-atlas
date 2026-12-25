# DocZbs/ShallowTraining

⭐ 4 · Python · 推送 2026-12-23 · [GitHub](https://github.com/DocZbs/ShallowTraining) · [官网](https://doczbs.github.io/ShallowTraining/) · 组织维护

**复现 Looped 模型浅层奖励微调研究的训练评测代码**

论文《Shallow Training, Deep Gains》的官方训练与评测代码：在循环（looped）模型中用更短 rollout 的奖励信号微调共享权重，推理时再按常规深度展开。覆盖四组实验——Looped-DiT 图像生成（GenEval 奖励）、Ouro/Dory 语言推理（GRPO）、Huginn/SenseNova-Loop 的 recurrent-block LoRA 适配器训练、LoopVL 视觉-语言训练（ChartQA/H800 配置）——每组附运行指南并列明所需模型权重、运行时与数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Looped-DiT 奖励微调：1-pass 训练在 GenEval 上得 83.6（Full 为 81.0）
- GRPO 训练的 Ouro/Dory 检查点可跨循环深度评测
- Huginn/SenseNova-Loop 支持 recurrent-block LoRA 适配器训练
- 权重复用实验支持 BBTT/TTBB 模式混合基础与训练权重

## 适用场景

- 复现论文中循环深度的奖励微调实验
- 在自己的任务上测试浅层训练对推理深度的影响
- 训练并评测 recurrent-block LoRA 适配器

## 场景标签

`模型评测` `图像生成` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L13: **If a model uses four passes at inference, how many does it need during training?** In a looped model, every pass 
> L23: ## Run an experiment

## 星数曲线

```mermaid
xychart-beta
    title "DocZbs/ShallowTraining 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `267fd806bc0d` · [字段定义](../../DATASET.md)*
