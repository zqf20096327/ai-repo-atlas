# ghadinehme/RoboBuilder

⭐ 19 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ghadinehme/RoboBuilder) · [官网](https://ghadinehme.com/robobuilder.github.io/) · 组织维护

**让编码 agent 联合设计机器人硬件与程序的基准**

MIT 出品的机器人共设计基准：编码 agent 用标准积木零件、电机与自定义 3D 打印件设计机器人本体及其开环电机程序，在从真实测量与视频学习得到的 MuJoCo 模拟器中通过障碍赛后，实物搭建并在真实赛道测试；真实失败视频回传给 agent 触发再设计。含 10 种障碍×3 难度的任务集、评分工具（robobuilder score）、面向任意编码 agent CLI 的适配器、四个参考 agent 的结果，以及数据集（Hugging Face，CC BY 4.0）。运行限于 Linux、Python 3.12，并需 bwrap 与 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种障碍×3 难度基准与统一排行榜评分命令
- 从真实测量与视频学习的 MuJoCo 模拟器（可断榫、轴承柔性、齿轮/链条打滑）
- 真实赛道闭环：失败视频回传驱动 agent 再设计
- 支持 Claude Code、Codex、Gemini CLI 及通用 headless CLI 适配器

## 适用场景

- 评测编码 agent 在物理约束设计任务上的能力
- 研究 sim-to-real 差异对 agent 设计的影响
- 用评分命令复现论文主表结果

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L15: **RoboBuilder** is a benchmark in which coding agents co-design a robot's hardware and its motor program from stand
> L36: This repository holds the benchmark, the learned simulator, the harness and adapters for any coding-agent CLI, the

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5220dbb9038a` · [字段定义](../../DATASET.md)*
