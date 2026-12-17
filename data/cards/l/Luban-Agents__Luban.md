# Luban-Agents/Luban

⭐ 109 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Luban-Agents/Luban) · [官网](https://liutong-luban-project.netlify.app/) · 组织维护 · 中文 README

**面向机器人任务的具身智能体组装框架：规划-执行-验证闭环**

通过任务图连接规划、原子技能执行、独立验证器、记忆与经验更新：每个节点由指令、多视角观测与可用技能定义目标、依赖与完成标准；策略产生动作，验证器检查后续观测与环境反馈，节点内重试、重规划与分支修订用于局部失败后的恢复。包含 64 个原子技能目录、多尺度记忆与经验筛选检索模块，接入 RoboCasa365、RoboTwin、LIBERO 等仿真环境接口。CPU 上以 Python 3.11 + uv 安装即可运行离线示例，GPU 仿真需另行准备模拟器与许可资产；Apache 2.0 许可。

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

- Planner/Policy/Verifier/Memory 组件化组装，任务图定义节点依赖与完成标准
- 64 个原子技能目录，含参数、前置条件与执行预算约束
- 节点级与空间记忆保留进度，经验模块按任务/技能/本体条件检索复用
- 接入 RoboCasa365、RoboTwin、LIBERO 等多环境评测接口

## 适用场景

- 为不同机器人和传感器组装具身任务执行管线
- 在仿真环境中评测厨房、双臂、导航等机器人任务
- 复用已验证节点经验加速同类任务的执行

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `58838e6bc773` · [字段定义](../../DATASET.md)*
