# google-deepmind/mujoco_playground

⭐ 2,370 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google-deepmind/mujoco_playground) · [官网](https://playground.mujoco.org) · 组织维护

**给机器人研究者提供仿真与真机端到端的 RL 环境/工作流**

MuJoCo 团队基于 MuJoCo/MuJoCo Warp 构建的机器人环境、强化学习任务与硬件工作流套件，覆盖全身运动跟踪、遥操作、系统辨识、Sim2Real 与桌面操作任务，机器人定义配对仿真与硬件实体。通过 CLI 提供 train/play/deploy/teleop/sysid/view_log 命令，可训练 PPO 策略并在 MuJoCo Studio 网页查看器中检查、零样本部署到从动臂；硬件 SDK 以可选 extras 按需安装。RSS 2025 的 JAX/MJX 环境保留于 rss2025 但不再上传 PyPI。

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

- 仿真与真机配对的端到端工作流（sim/real 切换）
- CLI 支持 train/play/deploy/teleop/sysid/view_log
- 支持用编码 agent 通过提示词启动桌面操作任务
- GPU 上 8,192 并行环境训练，支持 CUDA 12/13

## 适用场景

- 在仿真中训练 RL 策略并部署到 SO-101 真机臂
- 用编码 agent 通过自然语言指令控制仿真/真机机器人
- 做 Sim2Real 迁移与系统辨识实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: MuJoCo Playground is a suite of robot environments, reinforcement learning tasks, and hardware workflows built by t
> L49: Try the interactive Quickstart Colab (no local install required), control a sim/real robot with your coding agent, 

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/mujoco_playground 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2248 --> 2381
    line [2259, 2280, 2294, 2298, 2301, 2304, 2306, 2308, 2312, 2316, 2321, 2323, 2324, 2327, 2331, 2337, 2348, 2349, 2353, 2354, 2356, 2359, 2360, 2362, 2368, 2370]
```

2026-11-07 2,259 → 2026-12-07 2,370（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `65d9b7868a42` · [字段定义](../../DATASET.md)*
