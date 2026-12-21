# lucidrains/supermimic-pytorch

⭐ 21 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lucidrains/supermimic-pytorch) · 个人维护

**研究者的 SuperMimic 人形全身控制世界模型非官方 PyTorch 实现**

对 Berkeley 论文 SuperMimic（用一个可微世界模型缩放人形全身控制）的非官方 PyTorch 复现库，以 pip 包形式提供。附多个训练实验脚本：HalfCheetah 跟踪、RUKA-v2 手部在 MuJoCo 力矩控制下的模仿、Unitree Go2 四足动作捕捉跟踪、MicroDuck 双足从零学步与崎岖地形行走、Wonik Allegro 手内旋转，并支持从 RGB 视频经 WiLoR 提取关键点做动作重定向。README 大部分内容为实验说明与 20 余条 BibTeX 引用，未给出仿真环境依赖的安装说明。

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

- 提供 pip 安装的 SuperMimic 非官方 PyTorch 实现
- 附 HalfCheetah、RUKA-v2 手、Unitree Go2、MicroDuck 双足、Allegro 手内旋转等多个训练脚本
- 支持从原始 RGB 视频经 WiLoR 提取 3D 手部关键点训练策略
- MicroDuck 实验覆盖崎岖地形、起身、躲避球、自博弈足球等任务

## 适用场景

- 复现论文中的可微世界模型全身控制实验
- 在 MuJoCo 中训练手部或四足的运动模仿策略
- 从人手视频重定向训练机械手策略

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Unofficial implementation of Supermimic, Scaling Humanoid Whole-Body Control with One Differentiable World Model, fr
> L12: $ pip install supermimic-pytorch
> L26: Toy `HalfCheetah-v5` experiment - trains an `x-ppo` expert, then tracks an 8-dim pose subset (no velocities or task

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/supermimic-pytorch 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 20, 21, 21]
```

2026-11-22 15 → 2026-12-21 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `58c898edea73` · [字段定义](../../DATASET.md)*
