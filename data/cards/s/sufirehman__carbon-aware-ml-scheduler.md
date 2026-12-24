# sufirehman/carbon-aware-ml-scheduler

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sufirehman/carbon-aware-ml-scheduler) · [官网](https://carbon-aware-ml-scheduler.vercel.app) · 个人维护

**为研究者提供基于英国电网碳强度的 ML 训练低碳调度工具**

以 Python 库形式提供的碳感知调度系统：读取英国 National Grid/NESO 实时与 48 小时碳强度预报及 Octopus Agile 电价，结合启发式调度与 Q-learning 强化学习策略，给出立即运行、最优低碳窗口或分段执行的执行计划，并用 CodeCarbon 测量与对比碳排放。附交互式 Streamlit 多页仪表盘与 FastAPI 服务。论文实验报告相对立即执行减少 28–34% CO₂；RL 部分为研究策略，未在未见过天数上训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启发式 + Q-learning 双引擎，按电网波动自动选择策略
- 读取 NESO 实时与 48h 碳强度预报（全国/14 区域/邮编）
- CodeCarbon 集成的排放测量与多策略对比
- pip 安装的 Python 库，附 Streamlit 仪表盘与 FastAPI 服务

## 适用场景

- 为自己的 ML 训练任务寻找低碳排放的执行时间窗口
- 对比立即执行、启发式与 RL 调度的碳减排效果
- 搭建面向英国电网数据的碳感知调度分析面板

## 场景标签

`强化学习` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L14: A **reinforcement learning–driven carbon-aware scheduling system** that dynamically optimises machine learning work
> L118: - 🧠 Heuristic + RL scheduling engine — automatically selects best strategy
> L121: - 📊 Interactive multi-page Streamlit dashboard

## 星数曲线

```mermaid
xychart-beta
    title "sufirehman/carbon-aware-ml-scheduler 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c56eb86a1b56` · [字段定义](../../DATASET.md)*
