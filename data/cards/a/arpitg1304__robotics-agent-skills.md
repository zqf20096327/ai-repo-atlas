# arpitg1304/robotics-agent-skills

⭐ 451 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/arpitg1304/robotics-agent-skills) · 个人维护

**让 AI 编码助手编写机器人软件的 24 个技能集与仿真验证 harness**

以 SKILL.md 文件形式为 AI 编码 agent 提供机器人领域上下文知识，覆盖 ROS 1/ROS 2、感知、测试、bringup、Docker、安全、机器人学习（LeRobot/模仿学习/强化学习）、MuJoCo 与 Isaac Sim 等主题；附带实验性的 rah 闭环 harness：agent 探测装置、编写代码、在 ARMATURE 仿真中运行并对照 held-out seed 验证。README 自述方法技能的效果仍在评估中，仿真结果不代表硬件迁移有效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 24 个 SKILL.md 技能文件，按 7 个插件分组组织
- 支持 Claude Code 插件、npx skills CLI、install.sh 三种安装方式
- rah 闭环 harness：仿真运行、评估器报告、dev/held-out seed 分离
- evals/ 目录提供带技能与不带技能的同 prompt 对比

## 适用场景

- 为 ROS 2 项目安装技能包让编码助手生成带 QoS 与测试的节点代码
- 用 rah harness 让 agent 在仿真中迭代编写并验证抓放任务程序
- 为 LeRobot 硬件上的模仿学习项目加载配套技能组合

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L13: General-purpose coding agents know ROS syntax, but they miss the robotics details that
> L20: |**What**|24 `SKILL.md` files an agent loads as context: ROS1/ROS2, perception, testing, bringup, Docker, security,
> L65: Each skill is a directory with a `SKILL.md` (YAML frontmatter plus guidance, examples and

## 星数曲线

```mermaid
xychart-beta
    title "arpitg1304/robotics-agent-skills 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 450 --> 452
    line [451, 451]
```

2026-12-09 451 → 2026-12-11 451（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `525b8c31e2d8` · [字段定义](../../DATASET.md)*
