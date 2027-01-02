# lucidrains/supermimic-pytorch

⭐ 22 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lucidrains/supermimic-pytorch) · 个人维护

**Supermimic 论文的非官方 PyTorch 实现：人形全身控制策略训练库**

Qiayuan Liao 等人 Supermimic 论文（Scaling Humanoid Whole-Body Control with One Differentiable World Model）的非官方 PyTorch 实现。核心机制是可微世界模型加 WM-BPTT 训练控制策略，附带 x-ppo 专家训练与姿态跟踪。README 给出多个训练实验脚本：HalfCheetah、RUKA-v2 手部（含从 RGB 视频提取关键点的重定向）、Unitree Go2 四足、MicroDuck 双足（行走、崎岖地形、起身、躲球、技能组合）、Asimov-1 人形步态/深蹲/滚球、Wonik Allegro 手内旋转。以 pip 包安装，训练脚本用 uv 运行。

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

- 可微世界模型 + WM-BPTT 的策略训练实现
- 提供 HalfCheetah、四足、双足、人形、灵巧手等多组训练脚本
- 支持从原始 RGB 视频经 WiLR 提取 3D 手部关键点做重定向训练
- pip 安装 + uv 运行的训练脚本入口

## 适用场景

- 复现 Supermimic 世界模型全身控制训练流程
- 在 MuJoCo 仿真中训练人形/双足/灵巧手控制策略
- 从真人手部视频重定向训练机械手策略

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Unofficial implementation of Supermimic, Scaling Humanoid Whole-Body Control with One Differentiable World Model, fr
> L26: Toy `HalfCheetah-v5` experiment - trains an `x-ppo` expert, then tracks an 8-dim pose subset (no velocities or task

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/supermimic-pytorch 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-24", "2027-01-02"]
    y-axis "stars" 15 --> 23
    line [16, 17, 18, 20, 21, 22, 22]
```

2026-12-04 16 → 2027-01-02 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ea628a20bb09` · [字段定义](../../DATASET.md)*
