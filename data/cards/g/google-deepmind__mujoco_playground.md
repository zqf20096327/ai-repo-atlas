# google-deepmind/mujoco_playground

⭐ 2,467 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google-deepmind/mujoco_playground) · [官网](https://playground.mujoco.org) · 组织维护

**面向机器人研究者的仿真与真机 RL 训练环境库**

MuJoCo 团队在 MuJoCo/MuJoCo Warp 之上构建的机器人环境套件，包含仿真与真机配对环境、强化学习任务与硬件工作流，覆盖 SO-101/YAM 等机器人的遥操作、系统辨识、sim2real 部署与全身运动跟踪。提供 train/eval/play/deploy/teleop/sysid/view_log 等 CLI 命令，可用 RSL-RL 训练 PPO 策略并零样本部署到实体机械臂；硬件 SDK 以可选 extra 按需安装。支持 PyPI 安装、uvx 直接运行与 Colab 快速开始。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仿真与真机配对的端到端机器人环境与硬件工作流
- RSL-RL 训练 RL 策略，支持 CPU/GPU 并行训练并部署到真机
- 通过 coding agent 以提示词启动机器人操作任务（AGENT_PROMPT.md）
- 硬件 SDK 为可选 extra，仿真-only 安装保持轻量

## 适用场景

- 在仿真中训练操作策略并零样本部署到 SO-101 实体机械臂
- 用 Colab 快速体验机器人环境而无需本地安装
- 通过编码代理对话式控制仿真或真机机器人
- 做 sim2real 与系统辨识实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: MuJoCo Playground is a suite of robot environments, reinforcement learning tasks, and hardware workflows built by t
> L102: Optionally set up the SO-101 hardware, train the wrist-camera policy (`SO101PickCubeVision`), and deploy zero-shot

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/mujoco_playground 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2350 --> 2477
    line [2360, 2362, 2368, 2370, 2372, 2380, 2386, 2390, 2395, 2399, 2403, 2411, 2415, 2418, 2421, 2426, 2428, 2429, 2433, 2434, 2437, 2447, 2463, 2467, 2467]
```

2026-12-03 2,360 → 2027-01-02 2,467（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `434e718f5629` · [字段定义](../../DATASET.md)*
