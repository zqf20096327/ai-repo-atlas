# Mattral/rlpost

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Mattral/rlpost) · 个人维护

**从零实现的 LLM 后训练库：SFT/奖励模型/PPO/DPO**

rlpost 是一个 Python 包，提供语言模型后训练的命令：监督微调、奖励模型训练、PPO 与 DPO。核心特点是逐项测试验证：DPO 损失与策略梯度在 TRL 1.17.1 之间做一致性测试，梯度累积、GAE 递归、KL 惩罚梯度、断点续训均以封闭形式或等值断言测试。README 明确列出未完成事项（无训练基准、run-ppo 未接入模型 id 与数据集）。CPU 上可用 tiny 模型运行，不下载外部模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DPO 损失与 TRL 1.17.1 DPOTrainer 做数值一致性测试
- KL 惩罚梯度与解析梯度逐项验证，拒绝 k1 形式
- 断点续训与不间断训练的权重用 torch.equal 断言等值
- CPU 上 tiny_lm 快速启动，不下载模型

## 适用场景

- 从实现层面学习 RLHF 后训练算法的内部机制
- 以 TRL 为参照验证自研 DPO/PPO 实现的数值正确性
- 在小模型上跑通 SFT→奖励模型→PPO/DPO 流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: rlpost is a Python package for post-training a language model. The commands train with supervised fine-tuning, a rew
> L11: The sigmoid DPO loss and the policy gradients match TRL 1.17.1 `DPOTrainer._compute_loss` in tests/test_dpo_engine.

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/rlpost 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-26"]
    y-axis "stars" 25 --> 29
    line [28, 26, 27, 28, 27, 27]
```

2026-11-27 28 → 2026-12-26 27（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2c7dd1957496` · [字段定义](../../DATASET.md)*
