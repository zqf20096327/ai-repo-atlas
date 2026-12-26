# robot-agent-exploration/skills-lib

⭐ 27 · Python · 推送 2026-10-19 · [GitHub](https://github.com/robot-agent-exploration/skills-lib) · [官网](https://robot-agent-exploration.com/) · 组织维护

**机器人 agent 在真机上习得的任务技能库，按机器人本体分库**

该仓库保存由 RAX 框架驱动的编码 agent（Claude Code 或 Codex CLI）在真实机器人上探索任务后写下的可执行技能，每个机器人本体一个分支（rby1、franka），每个技能附带前置条件、检查项、失败模式与运行记录、相机帧等证据。技能按 draft/verified/deprecated 状态跟踪，后续会话读取、运行或组合匹配的技能，并把改进合并回库。使用方式为 git clone 对应分支后按 INDEX.md 调用，贡献需通过 check_skills.py 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个机器人本体一个分支的技能库组织（rby1 6 个技能、franka 5 个技能）
- 技能附带前置条件、失败模式、运行记录与相机帧等证据
- draft/verified/deprecated 状态基于运行证据跟踪
- 提供 check_skills.py 脚本校验贡献与 NEW_ROBOT.md 接入新机器人流程

## 适用场景

- 为同类机器人的新任务检索并复用已验证技能
- 在新场景中组合既有技能并回馈改进
- 按技能状态与证据评估其可复用性

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: no demonstrations, and compiles what worked into code. **This repository keeps what those
> L14: Each skill is an executable procedure the agent wrote while it explored a task, stored
> L28: `main` holds the protocol. **Each robot embodiment has its own branch**, with one folder

## 星数曲线

```mermaid
xychart-beta
    title "robot-agent-exploration/skills-lib 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-22", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-14 26 → 2026-12-26 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8293d3b5044e` · [字段定义](../../DATASET.md)*
