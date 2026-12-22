# arpitg1304/robotics-agent-skills

⭐ 482 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/arpitg1304/robotics-agent-skills) · 个人维护

**让 AI 编码助手编写机器人软件的 28 个技能包与仿真验证 harness**

提供两部分内容：18 个稳定版 SKILL.md 知识技能，覆盖 ROS 1/2、感知、测试、部署、安全、机器人学习与仿真，使 agent 生成的代码具备正确的 QoS、生命周期处理与安全关闭；以及实验性的 code-as-policy 方法与 rah（Robotics Agent Harness）：agent 编写 Python 策略程序，在 MuJoCo 或浏览器端 ARMATURE 仿真器中运行，按 dev/held-out 种子评分并逐步修复。技能以 Claude Code 插件或任何读取 SKILL.md 的 agent 安装，另含 robot-env-protocol 连接协议与一致性测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个机器人技能（SKILL.md），覆盖 ROS、感知、测试、安全、LeRobot、MuJoCo、Isaac Sim 等主题
- rah harness 在仿真中运行并按 held-out 种子评分策略，逐步记录证据
- robot-env-protocol 协议使任意仿真器或机器人可接入任意 harness，附一致性套件
- 技能可作为 Claude Code 插件安装，或用于任何读取 SKILL.md 的 agent

## 适用场景

- 让 Claude Code/Cursor/Copilot 写出符合 QoS 与生命周期规范的 ROS 2 代码
- 在 MuJoCo/ARMATURE 中验证 agent 写的机器人抓取与堆叠策略
- 以 code-as-policy 方法让 agent 从相机图像开发并修复机械臂程序

## 场景标签

`编码 Agent` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L43: - **Robotics knowledge skills** *(stable)*. 18 `SKILL.md` files
> L50: The skills install as Claude Code plugins, or into any agent that reads `SKILL.md` files.
> L39:  and repairs it from what each step recorded. **`rah`** (Robotics Agent Harness) runs those

## 星数曲线

```mermaid
xychart-beta
    title "arpitg1304/robotics-agent-skills 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 448 --> 485
    line [451, 453, 454, 455, 456, 457, 458, 467, 470, 478, 482]
```

2026-12-09 451 → 2026-12-22 482（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `76ae2bf73bb2` · [字段定义](../../DATASET.md)*
