# lucidrains/supermimic-pytorch

⭐ 22 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucidrains/supermimic-pytorch) · 个人维护

**机器人科研者：训练可微世界模型人形全身控制策略**

lucidrains 维护的 SuperMimic 非官方 PyTorch 实现（Qiayuan Liao 等，Berkeley）。提供可微世界模型（WM-BPTT）用于训练人形/双足/四足/灵巧手的全身控制策略。README 给出 pip 安装与多个 uv 运行的实验脚本：HalfCheetah 专家训练、RUKA-v2 手部动作追踪与视频重定向（WiLoR 提取 3D 关键点）、Unitree Go2 动作捕捉追踪、MicroDuck 步态/崎岖地形/站起/躲避球/技能系列、Asimov-1 步态/深蹲/球平衡、Wonik Allegro 手内转方块。结果以图表与动画展示。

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

- pip 安装的库 + uv 运行的 10+ 个实验训练脚本
- 视频到 RUKA-v2 手部重定向：WiLoR 从 RGB 视频提取 3D 手部关键点
- MicroDuck 立体视觉演员（对极代价体 + 高度图重建）与接触预测辅助
- Asimov-1/Allegro 使用 PPO + PCGrad(WM-BPTT) 联合训练与视觉蒸馏

## 适用场景

- 训练人形/双足机器人全身控制策略
- 从动作捕捉或 RGB 视频追踪并重定向手部运动
- 在 MuJoCo 中复现四足与人形步态实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Unofficial implementation of Supermimic, Scaling Humanoid Whole-Body Control with One Differentiable World Model, fr
> L9: ## Install
> L29: $ uv run train_cheetah.py

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/supermimic-pytorch 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-27"]
    y-axis "stars" 15 --> 23
    line [16, 17, 18, 20, 21, 22, 22]
```

2026-11-28 16 → 2026-12-27 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6b2ad3833e59` · [字段定义](../../DATASET.md)*
