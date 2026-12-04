# hsahovic/poke-env

⭐ 545 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/hsahovic/poke-env) · [官网](https://poke-env.readthedocs.io/) · 个人维护

**Python 库：在 Pokémon Showdown 上构建对战 bot 与 RL 实验**

poke-env 是一个连接 Pokémon Showdown 对战服务器的 Python 接口库，用于构建脚本化 agent、自博弈实验和强化学习工作流。用户可通过继承 Player 类并覆写 choose_move 实现自定义 bot，库内置 RandomPlayer 等可直接对战的玩家实现。要求 Python >= 3.10 与可访问的 Showdown 服务器，训练与本地开发推荐自建服务器（--no-security 关闭限流）。数据文件改编自 Showdown 的 js 数据文件，文档托管于 Read the Docs。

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

- 通过继承 Player 并覆写 choose_move 构建自定义对战 bot
- 内置 RandomPlayer，可开箱运行两个 bot 的本地对战
- 支持脚本化 agent、自博弈实验与强化学习工作流
- 数据文件改编自 Pokémon Showdown 的 js 数据文件

## 适用场景

- 训练强化学习 agent 在 Pokémon 对战梯子上对战
- 搭建本地 Showdown 服务器进行自博弈实验
- 基于 Smogon 使用统计生成对战队伍

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: `poke-env` is a Python library for building scripted agents, self-play
> L10: experiments, and reinforcement learning workflows on
> L11: Pokemon Showdown.

## 星数曲线

```mermaid
xychart-beta
    title "hsahovic/poke-env 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04"]
    y-axis "stars" 531 --> 546
    line [536, 538, 532, 541, 542, 541, 542, 544, 545, 545]
```

2026-11-01 536 → 2026-12-04 545（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `55a665a2befc` · [字段定义](../../DATASET.md)*
