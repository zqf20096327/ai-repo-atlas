# ghadinehme/RoboBuilder

⭐ 19 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ghadinehme/RoboBuilder) · [官网](https://ghadinehme.com/robobuilder.github.io/) · 组织维护

**科研机器人软硬件协同设计基准：编码 agent 设计机器人并经真机验证**

MIT 发布的 RoboBuilder 基准仓库：编码 agent 从积木兼容零件、电机和自定义 3D 打印件中协同设计机器人硬件与开环电机程序，通过课程障碍关卡。包含 10 种障碍×3 难度的任务集、基于 MuJoCo 的可学习仿真器、面向任意编码 agent CLI 的适配器、`robobuilder score` 评分命令、四个参考 agent 的结果与设计，以及真机构建与拍摄测试所需的全部物料。安装要求 Linux、Python 3.12、bubblewrap 与 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种障碍×3 难度、每级 4 类任务及 All-in-one 任务的基准体系
- 带可断开凸点关节、柔性轴承与扭矩-转速电机模型的 MuJoCo 学习仿真器
- 真机闭环：每次仿真通过均实物搭建测试，失败视频回传给 agent 重新设计
- 提供 Claude Code、Codex、Gemini CLI 适配器及通用无头 CLI 适配器

## 适用场景

- 评测编码 agent 在机器人软硬件协同设计任务上的表现
- 在仿真与真机回路中研究 sim-to-real 差距的修正
- 复现论文排行榜并添加自己的 agent 模型

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L15: **RoboBuilder** is a benchmark in which coding agents co-design a robot's hardware and its motor program from stand
> L36: This repository holds the benchmark, the learned simulator, the harness and adapters for any coding-agent CLI, the
> L57: - **Any coding agent.** Adapters for Claude Code, Codex and Gemini CLI, and a generic adapter for any headless CLI;

## 星数曲线

```mermaid
xychart-beta
    title "ghadinehme/RoboBuilder 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 20
    line [5, 6, 7, 8, 10, 12, 13, 15, 17, 18, 19, 19]
```

2026-12-03 5 → 2026-12-25 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a4916b020400` · [字段定义](../../DATASET.md)*
