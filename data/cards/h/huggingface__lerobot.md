# huggingface/lerobot

⭐ 29,662 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/lerobot) · [官网](https://huggingface.co/docs/lerobot) · 组织维护 · 中文 README

**机器人端到端学习 PyTorch 库：模型、数据集与工具**

Hugging Face 的机器人学开源库，提供模型、数据集与工具三部分：统一的 Robot 接口标准化对多种机器人与遥操作设备的控制；LeRobotDataset 格式（Parquet+MP4）托管于 Hugging Face Hub 支持存储、流式与可视化；以 PyTorch 实现模仿学习、强化学习、VLA、世界模型与奖励模型等策略，并提供训练、仿真评测（LIBERO、MetaWorld）与真机部署的 CLI。面向真实世界机器人学习的研究者与开发者，通过第三方插件机制扩展策略与硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 9,274 位贡献者
- 涨星:近 1 天 **+32**(自 20261016 起算)
- 安装:pypi 包 `lerobot` 月下载 237,322

## 能力要点

- 硬件无关的 Python 接口，覆盖 SO101、Unitree G1 等多种机器人与遥操作设备
- LeRobotDataset 标准格式（Parquet + MP4）托管于 Hugging Face Hub
- lerobot-train/eval/rollout/record 等 CLI 覆盖训练、评测与真机部署
- 策略与硬件均可通过 lerobot_policy_/lerobot_robot_ 等前缀包自动发现扩展

## 适用场景

- 用低成本机械臂采集数据并训练模仿学习策略
- 在 LIBERO、MetaWorld 等仿真基准上评测策略
- 将训练好的 VLA 模型部署到真机执行任务
- 为自研机器人接入统一的数据采集与训练工具链

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L12: **LeRobot** aims to provide models, datasets, and tools for real-world robotics in PyTorch. The goal is to lower th
> L18: 🤗 State-of-the-art policies that have been shown to transfer to the real-world ready for training and deployment.
> L74: LeRobot implements state-of-the-art policies in pure PyTorch, covering Imitation Learning, Reinforcement Learning, 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/lerobot 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 28994 --> 29706
    line [29053, 29085, 29109, 29126, 29137, 29157, 29177, 29206, 29227, 29240, 29250, 29262, 29291, 29364, 29390, 29403, 29428, 29435, 29489, 29507, 29540, 29558, 29571, 29594, 29616, 29639, 29647]
```

2026-11-25 29,053 → 2026-12-24 29,647（+594）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `aaa38f20b8f7` · [字段定义](../../DATASET.md)*
