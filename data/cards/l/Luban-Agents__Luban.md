# Luban-Agents/Luban

⭐ 110 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Luban-Agents/Luban) · [官网](https://luban-agents.github.io/) · 组织维护 · 中文 README

**具身智能体框架：规划-执行-验证-记忆闭环**

以任务图组织机器人具身任务的框架：Planner 从 64 个原子技能中选择并参数化操作，Policy 生成动作，Verifier 依据观测与环境反馈检查完成条件，失败时支持重试、节点内重规划与分支修订；多尺度记忆保留观测、空间关系与已完成节点事实，经验演化模块基于配对评估记录筛选并检索可复用经验。提供 Python/uv 安装路径与 CPU 离线检查流程，GPU 仿真需另行配置模拟器与策略服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 64 个原子技能与 25 个技能组合的三轮仿真评估结果表
- 任务图驱动的规划-执行-独立验证闭环
- 节点级与空间记忆，支持经验的筛选、检索与更新
- 对接 RoboCasa365、RoboTwin、LIBERO 等多环境接口

## 适用场景

- 搭建跨任务、跨环境、跨机器人本体的具身智能体
- 在仿真环境中评估技能与技能组合的成功率
- 复用节点级执行经验以指导后续动作选择

## 场景标签

`Agent 框架` `Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An embodied-agent framework across tasks, environments and robot embodiments
> L13: Luban connects planning, atomic-skill execution, independent verification, memory and experience updates through a 
> L19: |Agent assembly|Compose Planner, Policy, Verifier and Memory for the robot, sensors, environment and available skil

## 星数曲线

```mermaid
xychart-beta
    title "Luban-Agents/Luban 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 119
    line [19, 108, 110, 107, 108, 109, 110, 110]
```

2026-12-09 19 → 2026-12-24 110（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `dd31ae099310` · [字段定义](../../DATASET.md)*
