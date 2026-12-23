# lucidrains/SRT-H

⭐ 30 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/SRT-H) · 个人维护

**SRT-H 手术机器人分层策略的模型架构 PyTorch 实现**

lucidrains 对斯坦福/约翰霍普金斯 SRT-H 论文模型架构的开源实现：提供 FlowDAgger UI 命令行工具（srt-dagger），可在任意 Gymnasium 环境中运行；内置五个 Nim 模拟手术环境的 toy 模拟器（胆囊切除、阑尾切除、疝气、缝合等）用于层级策略端到端测试；支持从状态到视觉观测的 DAgger 蒸馏运行脚本，并包含基于 MuJoCo Warp 的稀疏奖励双手缝合任务训练流程。面向机器人模仿学习研究者。README 未给出包安装说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- srt-dagger 命令行支持任意 Gymnasium 环境
- 五个 CPU 多视角渲染 toy 手术模拟环境
- 状态到视觉的 DAgger 蒸馏评估脚本
- 稀疏奖励下的双手缝合技能训练（Success-Guided Sampling + x-ppo）

## 适用场景

- 复现 SRT-H 手术机器人策略的架构实现
- 在模拟手术环境中做模仿学习蒸馏实验
- 研究稀疏奖励下的机器人操作技能链

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of the model architecture for SRT-H out of Stanford / Johns Hopkins
> L25: Toy Nim mockup environments (`cholecystectomy`, `appendectomy`, `inguinal_hernia`, `ventral_hernia`, `suturing`) wi

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SRT-H 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-24 30 → 2026-12-23 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `818ac6a03f03` · [字段定义](../../DATASET.md)*
