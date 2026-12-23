# lucidrains/SRT-H

⭐ 30 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/SRT-H) · 个人维护

**SRT-H 自主手术分层模仿学习模型架构实现**

Stanford / Johns Hopkins 提出的 SRT-H（通过语言条件模仿学习实现自主手术的分层框架）模型架构的开源实现，标注为 wip。提供 FlowDAgger UI 命令行工具，可对接任意 Gymnasium 环境运行；内置五个腹腔镜手术玩具模拟环境（胆囊切除、阑尾切除等）用于层级策略的端到端测试，支持状态到视觉的 DAgger 蒸馏运行，并通过 Success-Guided Sampling 与 x-ppo 从纯稀疏二值奖励学习双臂缝合任务。附多篇相关论文的 BibTeX 引用。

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

- 实现 SRT-H 分层手术策略模型架构
- srt-dagger 命令行支持任意 Gymnasium 环境
- 五个 mock 手术模拟环境（CPU 多视角渲染）用于端到端测试
- 稀疏奖励双臂缝合训练（SGS + MuJoCo Warp）

## 适用场景

- 复现或研究 SRT-H 手术机器人模仿学习策略
- 在模拟手术环境中做策略蒸馏与训练实验
- 搭建机器人操作任务的稀疏奖励强化学习流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of the model architecture for SRT-H out of Stanford / Johns Hopkins
> L25: Toy Nim mockup environments (`cholecystectomy`, `appendectomy`, `inguinal_hernia`, `ventral_hernia`, `suturing`) wi
> L62: Bimanual dVRK curved-needle pickup and two-hole wound-lip threading learned from pure binary sparse reward via Succ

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a46892fe0fbb` · [字段定义](../../DATASET.md)*
