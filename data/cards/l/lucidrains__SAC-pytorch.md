# lucidrains/SAC-pytorch

⭐ 73 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/lucidrains/SAC-pytorch) · 个人维护

**Soft Actor-Critic 强化学习算法的 PyTorch 实现**

以 PyTorch 实现的 Soft Actor-Critic 及其多项改进：基础 SAC 之外还提供 Soft Mellowmax 单 critic 变体（仅在恰好一个 critic 时支持）和 DAMPER 回报优先梯度控制。使用方式为导入 SAC 类并传入 actor 与 critics 构造智能体，附带 LunarLander 训练脚本，用 uv 运行。README 大部分篇幅为约 20 篇所引论文的 BibTeX 引文。未提供安装包或文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAC 基础算法的 PyTorch 实现，通过构造 actor/critic 使用
- 支持 Soft Mellowmax 单 critic 变体（仅限一个 critic）
- 支持 DAMPER 回报优先梯度控制，含命令行开关
- 附 LunarLander 训练脚本，可用 uv 运行

## 适用场景

- 在连续控制任务上训练 SAC 智能体
- 实验 Soft Mellowmax、DAMPER 等 SAC 改进
- 机器人或游戏环境中做 model-free 强化学习研究

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L1: ## SAC (Soft Actor Critic) - Pytorch
> L3: Implementation of Soft Actor Critic and some of its improvements in Pytorch. Interest comes from watching this lectu

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SAC-pytorch 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-10-31 72 → 2026-12-03 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `28adcefdf2b8` · [字段定义](../../DATASET.md)*
