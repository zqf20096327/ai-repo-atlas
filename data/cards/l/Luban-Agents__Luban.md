# Luban-Agents/Luban

⭐ 109 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Luban-Agents/Luban) · [官网](https://liutong-luban-project.netlify.app/) · 组织维护 · 中文 README

**跨任务、环境与机器人本体的具身智能体框架**

Luban 以任务图连接规划、原子技能执行、独立验证与记忆更新：指令、多视角观测和可用技能定义每个节点的目标、依赖与完成标准；策略产生动作后由验证器检查后续观测与环境反馈，失败时通过重试、节点内重规划或分支修订恢复进度。提供 64 个原子技能与 25 个技能组合的仿真评测结果，支持 RoboCasa365、RoboTwin、LIBERO 等环境接口。CPU 上可离线安装验证（Python 3.11 + uv），GPU 仿真需另行准备模拟器与策略服务。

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

- 64 个原子技能，覆盖感知、移动、抓取、操作、导航与飞行
- 任务图驱动的规划-执行-验证-恢复闭环
- 多尺度记忆保留观测、空间关系与已完成节点事实
- 接入 RoboCasa365、RoboTwin、LIBERO、RoboSynChallenge 等环境接口

## 适用场景

- 在仿真环境中评测具身智能体的任务完成闭环
- 组装 Planner、Policy、Verifier 与 Memory 以适配不同机器人本体
- 在厨房、双臂、导航等任务中复用节点级经验

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An embodied-agent framework across tasks, environments and robot embodiments
> L19: |Agent assembly|Compose Planner, Policy, Verifier and Memory for the robot, sensors, environment and available skil

## 星数曲线

```mermaid
xychart-beta
    title "Luban-Agents/Luban 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10 --> 119
    line [19, 108, 110, 107, 108, 109, 109]
```

2026-12-09 19 → 2026-12-17 109（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `02f548ef517e` · [字段定义](../../DATASET.md)*
