# arpitg1304/robotics-agent-skills

⭐ 454 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/arpitg1304/robotics-agent-skills) · 个人维护

**让 AI 编码助手编写机器人软件的技能集与仿真验证 harness**

仓库分两部分：一是 17 个 SKILL.md 格式的机器人知识技能，覆盖 ROS 1/ROS 2、感知、测试、部署、安全、LeRobot、模仿与强化学习、MuJoCo 与 Isaac Sim，供读取 SKILL.md 的 agent 加载；二是实验性的 rah harness：agent 将机器人行为写成 Python 策略程序，在 ARMATURE 仿真器中运行、逐步记录证据并据记录迭代修复，以 dev/held-out 种子验证。安装方式包括 git clone 脚本、npx skills add 与 Claude Code plugin。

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

- 17 个 SKILL.md 机器人知识技能，按 foundations/middleware/感知/部署/学习/仿真组织
- rah harness 记录每步输入、结果与检查并按仿真 ground truth 评分
- 同一策略程序支持 run/live/verify 三种运行方式
- 提供 install.sh 与 npx skills add 的推荐技能组合

## 适用场景

- 让 Claude Code/Cursor/Copilot 等 agent 按 ROS 2 生产规范写代码
- 在仿真中迭代并验证 agent 写出的机器人策略程序
- 为 LeRobot 硬件或 MuJoCo/Isaac Sim 项目挑选技能组合

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: - **Robotics knowledge skills:** 17 `SKILL.md` files covering
> L24: Both install as Claude Code plugins or with any agent that reads `SKILL.md` files.

## 星数曲线

```mermaid
xychart-beta
    title "arpitg1304/robotics-agent-skills 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14"]
    y-axis "stars" 450 --> 455
    line [451, 453, 454]
```

2026-12-09 451 → 2026-12-14 454（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `832297d82b3f` · [字段定义](../../DATASET.md)*
