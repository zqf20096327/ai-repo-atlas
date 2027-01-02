# arpitg1304/robotics-agent-skills

⭐ 491 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/arpitg1304/robotics-agent-skills) · 个人维护

**让 AI 编码助手编写机器人软件的 28 项技能与仿真验证工具**

面向机器人开发的开源技能库：提供 28 个 SKILL.md 格式技能，覆盖 ROS 2/ROS 1、感知、测试、bringup、安全、LeRobot、模仿与强化学习、MuJoCo 与 Isaac Sim 等，供 Codex、Claude Code、Cursor、Copilot 等编码 agent 按需加载；另附 RAH harness，在 Armature/MuJoCo 仿真中记录 Python 策略的检查结果，辅助 agent 在多次试验间定位并修复代码。技能经 npx CLI 安装，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个机器人领域技能，含 18 个独立于仿真的知识技能与 10 个实验性 code-as-policy 技能
- RAH harness 在 Armature/MuJoCo 中追踪失败检查并定位到 Python 代码
- skills CLI 支持 Codex、Claude Code、Cursor、Copilot 四种编码 agent
- 提供推荐技能组合表，按 ROS 2 应用、感知管线、强化学习等项目类型搭配

## 适用场景

- 让编码 agent 检查我的 ROS 2 相机订阅 QoS 并编写帧中断测试
- 在仿真中让 agent 修复 Python 机械臂抓取策略并在新布局上验证
- 为 LeRobot 示教数据训练前排查丢帧与时序错误

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L4:  28 robotics skills, plus a harness that traces failures in Armature and MuJoCo back to Python code.
> L67: Run this in your robot project and choose your coding agent when prompted. The skills CLI supports Codex, Claude Co
> L81: These 18 skills work independently of the simulator. They help an agent catch issues that can be hard to spot in a 

## 星数曲线

```mermaid
xychart-beta
    title "arpitg1304/robotics-agent-skills 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 448 --> 493
    line [451, 453, 454, 455, 456, 457, 458, 467, 470, 478, 482, 484, 485, 487, 486, 489, 490, 490]
```

2026-12-09 451 → 2027-01-02 490（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f52a2e9cdd48` · [字段定义](../../DATASET.md)*
