# brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning

⭐ 1,728 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning) · [官网](https://www.biorxiv.org/content/10.64898/2026.11.26.769443v1) · 组织维护 · 中文 README

**类器官神经信号作为 LLM agent 策略输入的论文复现仓库**

配套 bioRxiv 预印本的代码与数据仓库：在 Godot 生存游戏中，把类器官微电极阵列（MEA）离线神经记录经特征提取后注入语言模型 agent 的提示与价值网络，用 PPO 训练策略适配器，并以配对受控实验（匹配种子与地图）比较完整回放、打乱与全零输入下的探索与生存表现。仓库提供论文全文、182 个原始 H5 电生理文件、96 个检查点、训练与逐局评估记录，以及 Python 3.12 下的离线复现命令；结论部分报告多数差异区间跨零，作者给出计量与审计说明。面向科研读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MEA 尖峰记录的四维特征提取与校准流程（L39）
- 冻结语言模型基座、PPO 更新策略适配器的训练设置（L41）
- 配对受控实验：96 个冻结模型 × 18,432 局对局（L53）
- 182 个原始 H5 电生理文件与 SHA-256 校验清单（L33）

## 适用场景

- 复现论文中的配对统计分析与区间估计
- 检视训练轨迹、策略更新记录与逐局评估凭据
- 研究神经信号回放作为 LLM agent 输入的实验范式

## 场景标签

`科研工具` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L4:  bioRxiv DOI
> L11: **Paper**　*Language Model Exploration and Survival Behavior Under Offline Replay of Organoid Neural Signals* (*A Pa
> L77: Both commands run offline on the included paired outcomes. Each writes a fresh run directory with results and input

## 星数曲线

```mermaid
xychart-beta
    title "brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 365 --> 1970
    line [498, 555, 614, 667, 726, 828, 838, 846, 869, 878, 801, 800, 755, 930, 1089, 1247, 1420, 1764, 1790, 1814, 1837, 1829, 1768, 1728, 1728]
```

2026-12-04 498 → 2027-01-02 1,728（+1,230）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d3740b329100` · [字段定义](../../DATASET.md)*
