# ZinYY/Online_RLHF

⭐ 96 · Python · 推送 2026-10-24 · [GitHub](https://github.com/ZinYY/Online_RLHF) · [官网](https://arxiv.org/abs/2502.07193) · 组织维护

**论文复现的 Online RLHF 训练管线，面向 LLM 后训练研究者**

对 NeurIPS'25 论文 "Provably Efficient Online RLHF with One-Pass Reward Modeling" 的 PyTorch 复现，由 OpenRLHF 仓库 fork 修改而来。将 RLHF 训练流程拆成可组合的步骤（SFT、RM、PPO、DPO、生成、评估、打分、数据集生成、结果收集），通过 recipe 列表自由编排训练配方；支持 regular 与 HVP 两种奖励模型、四种 rm_strategy、迭代起止控制，含被动阶段与部署时在线适应两阶段流程。README 明示 requirements.txt 不含 DeepSpeed、FlashAttention，单独安装可能不足以复现训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可组合 recipe 编排 RLHF 训练步骤（SFT/RM/PPO/DPO/generate/evaluate 等）
- 支持 regular 与 HVP 两种奖励模型及四种 rm_strategy 采样策略
- 含 HVP 相关 CLI 与数值行为的 CPU 测试
- 提供 ppo/dpo、迭代次数等命令行配置项

## 适用场景

- 复现论文中的 one-pass 奖励建模在线 RLHF 实验
- 组合不同训练步骤搭建自定义 RLHF 配方
- 在多 GPU 环境下运行 SFT、奖励模型与 PPO/DPO 训练

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: A PyTorch implementation of the NeurIPS'25 paper "Provably Efficient Online RLHF with One-Pass Reward Modeling". Thi
> L5: This repository is forked from OpenRLHF repo, and modified to implement our Online RLHF Pipeline.
> L92: Note: the training commands above additionally rely on components such as DeepSpeed and FlashAttention. `requiremen

## 星数曲线

```mermaid
xychart-beta
    title "ZinYY/Online_RLHF 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-29", "2026-12-02"]
    y-axis "stars" 94 --> 97
    line [95, 96, 96]
```

2026-10-30 95 → 2026-12-02 96（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `505ff59c92eb` · [字段定义](../../DATASET.md)*
