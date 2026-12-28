# systemind-team/Runtime-AI-Scientist

⭐ 16 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/systemind-team/Runtime-AI-Scientist) · [官网](https://systemind-team.github.io/Runtime-AI-Scientist/) · 组织维护

**为多智能体 AI 科学家提供运行时协调机制的论文官方代码**

论文 Can AI Scientists Coordinate at Runtime?（arXiv 2610.00980）的官方代码与评测层：提出 Runtime Agent Coordination（RAC），在每个 agent 交接点由当前 agent 依据研究实时状态选择下一个 agent，并可选施加工作契约与基于产物的验证。集成 ARK、Agent Laboratory、EvoScientist 三个宿主，提供共享的 N0–R3 策略、runner、schema 与预算账本，在 ResearchClawBench 上评测。结果为单种子探索性评测（10 任务，ARK 为 5 个）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- N0–R3 四级条件阶梯的统一评测框架与预算账本
- 三个宿主（ARK/Agent Laboratory/EvoScientist）适配器与 Docker Compose 隔离镜像
- 八子命令 CLI，多数命令零模型调用
- SharedNet Room 作为 R1–R3 的通信平面，每轮 episode 需新建

## 适用场景

- 在 ResearchClawBench 上对比不同协调条件的宿主表现
- 复现论文中的单种子探索性实验并扩展更多种子与任务
- 为已有 AI-scientist 宿主接入运行时协调层

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Runtime AI Scientist** is the official code for our paper **Can AI Scientists Coordinate at Runtime?** It introdu
> L23: This repository is the integration and evaluation layer behind the paper: one shared N0–R3 policy, runner, schema s
> L86: - **Live experiments:** a Linux host with Docker Compose, network access to your model provider, and disk space for

## 星数曲线

```mermaid
xychart-beta
    title "systemind-team/Runtime-AI-Scientist 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-12", "2026-12-26", "2026-12-28"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-11-29 13 → 2026-12-28 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b3866e962cfe` · [字段定义](../../DATASET.md)*
