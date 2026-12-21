# adityakamath/ros2-skill

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/adityakamath/ros2-skill) · [官网](kamathrobotics.com) · 个人维护

**让 AI agent 通过 JSON CLI 操作与检查 ROS 2 机器人的技能**

面向 Claude Code 的 agent 技能，封装单个 CLI（基于 rclpy）用于读取机器人状态与执行运动，无需 rosbridge。静态事实（话题、限位、控制器、测距传感器）来自随技能加载的机器人 profile，实时调用仅用于运行时状态；运动为闭环控制，带速度限幅、运动前检查（控制器、里程计、急停、电池）、障碍停车与 estop。支持视觉目标 track/follow、Nav2 状态、fast daemon 加速读取命令。需要 python3、rclpy、已 source 的 ROS 2 环境与 tmux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 JSON CLI（ros2_cli.py）覆盖话题、服务、动作、TF、Nav2、运动控制
- 运动闭环控制带障碍停车与 pre-motion 检查，非安全等级功能（文档明示）
- fast daemon 将只读命令响应从 1-5 s 缩至约 0.3 s
- profile 从工作空间自动构建并随技能加载进 agent 上下文

## 适用场景

- 用自然语言让 Claude 查看机器人话题、电池等状态
- 让 agent 驱动机器人前进指定距离并自动避障
- 基于颜色/形状/AprilTag 让机器人跟踪并跟随目标

## 场景标签

 · 领域:机器人/AI agent 工具

## 证据(README 行号)

> L5: Agent Skill that lets an AI agent (built for Claude Code) operate and inspect a ROS 2 robot through one JSON CLI on 
> L11: The agent reads `SKILL.md` (short) and loads `references/` on demand. Static facts (topics, limits, frames, control

## 星数曲线

```mermaid
xychart-beta
    title "adityakamath/ros2-skill 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-15", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-22 21 → 2026-12-21 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `acdcf4831a60` · [字段定义](../../DATASET.md)*
