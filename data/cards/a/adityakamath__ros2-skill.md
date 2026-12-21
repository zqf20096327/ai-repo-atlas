# adityakamath/ros2-skill

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/adityakamath/ros2-skill) · [官网](kamathrobotics.com) · 个人维护

**让 Claude Code agent 通过统一 CLI 检查与操控 ROS 2 机器人的技能**

一个面向 Claude Code 构建 agent 的技能包：通过单个 JSON CLI（基于 rclpy）对 ROS 2 机器人做话题/服务/参数/TF/Nav2 等检查与运动控制，无需 rosbridge。静态事实由机器人 profile 提供，运行时调用仅查实时状态；运动为闭环控制，带速度限制、运动前检查、障碍停止与 estop。依赖 python3、rclpy、已 source 的 ROS 2 环境（Kilted/Jazzy）与 tmux；经 git clone 安装到 Claude skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 JSON CLI 入口 ros2_cli.py 覆盖 ROS 2 图检查与运动控制
- 运动前检查与全路径障碍停止（LaserScan/点云/深度图），非安全等级功能
- fast daemon 使只读命令约 0.3 秒返回、闭环运动启动约 0.15 秒
- track/follow 支持颜色、形状、ArUco/AprilTag、模板与自定义检测器目标

## 适用场景

- 用自然语言让 agent 查询机器人话题与状态
- 通过对话指令驱动机器人闭环移动并自动避障
- 让机器人视觉跟踪并跟随颜色/标记目标

## 场景标签

 · 领域:机器人/agent 工具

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `04fe48dc1891` · [字段定义](../../DATASET.md)*
