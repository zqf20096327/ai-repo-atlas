# lucidrains/supermimic-pytorch

⭐ 22 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lucidrains/supermimic-pytorch) · 个人维护

**研究者的 Supermimic 可微世界模型非官方 PyTorch 实现**

对 Berkeley 团队 Supermimic 论文的非官方 PyTorch 实现：以一个可微世界模型扩展人形/机器人全身控制，提供从 HalfCheetah 专家训练、RUKA-v2 手部动作跟踪、Unitree Go2 四足动捕跟踪，到 MicroDuck 双足步态学习、崎岖地形行走、起身、避球、1v1 自博弈足球，以及 Wonik Allegro 手内旋转等系列训练脚本，均以 uv run 命令运行。基于 torch、MuJoCo，支持从 RGB 视频经 WiLoR 提取手部关键点训练策略。附论文引用列表。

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

- 可微世界模型（WM-BPTT）驱动的人形全身控制训练脚本
- 覆盖四足、双足、灵巧手、视频到策略重定向等多实验
- 支持前瞻接触预测、立体视觉 actor、技能库与自博弈足球

## 适用场景

- 复现 Supermimic 论文的世界模型策略训练实验
- 在 MuJoCo 中训练双足/四足/灵巧手的模仿与步态控制策略
- 从普通 RGB 视频提取手部动作并重定向到机器人手

## 场景标签

`强化学习` · 领域:训练与推理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `054d33ffe6f5` · [字段定义](../../DATASET.md)*
