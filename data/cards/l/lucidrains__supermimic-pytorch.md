# lucidrains/supermimic-pytorch

⭐ 22 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lucidrains/supermimic-pytorch) · 个人维护

**Berkeley SuperMimic 论文的 PyTorch 非官方实现：人形全身控制**

SuperMimic（基于单一可微世界模型的人形全身控制）的非官方 PyTorch 实现，提供 pip 安装与多个实验训练脚本：HalfCheetah 世界模型跟踪、RUKA-v2 灵巧手力矩控制与视频重定向（经 WiLoR 提取手部关键点）、Unitree Go2 四足运动跟踪、MicroDuck 双足行走/站立/地形/躲避/自对弈足球等任务，以及 Asimov-1 人形步态。面向机器人学习研究者复现论文实验，依赖 MuJoCo 物理仿真，训练入口以 uv run 脚本提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于可微世界模型（WM-BPTT）训练人形/双足/四足全身控制策略
- 支持从原始 RGB 视频经 WiLoR 提取 3D 手部关键点做策略训练
- 提供步态、站立、崎岖地形、视觉躲避、自对弈足球等实验脚本
- 可在 MuJoCo 下跟踪真实动捕数据（Go2、RUKA 手）

## 适用场景

- 复现 SuperMimic 论文中的人形全身控制实验
- 训练双足/四足机器人步态与技能策略
- 从视频动捕数据重定向训练灵巧手策略

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Unofficial implementation of Supermimic, Scaling Humanoid Whole-Body Control with One Differentiable World Model, fr
> L26: Toy `HalfCheetah-v5` experiment - trains an `x-ppo` expert, then tracks an 8-dim pose subset (no velocities or task

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/supermimic-pytorch 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 23
    line [15, 16, 17, 18, 20, 21, 22, 22]
```

2026-11-26 15 → 2026-12-25 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4bb491ae6947` · [字段定义](../../DATASET.md)*
