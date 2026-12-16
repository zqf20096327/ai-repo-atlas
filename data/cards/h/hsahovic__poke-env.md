# hsahovic/poke-env

⭐ 547 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/hsahovic/poke-env) · [官网](https://poke-env.readthedocs.io/) · 个人维护

**面向宝可梦 Showdown 对战 bot 的 Python 接口库**

poke-env 是一个 Python 库，用于在 Pokemon Showdown 上构建脚本化 agent、自博弈实验与强化学习工作流。用户通过 pip 安装后，连接一个 Pokemon Showdown 服务器（本地开发服务器需 git clone 源码并用 npm 安装），子类化 Player 并覆写 choose_move 即可实现自定义 bot；内置 RandomPlayer 可直接运行本地对战验证环境。要求 Python >= 3.10。文档与示例发布在 Read the Docs，并附 BibTeX 引用信息。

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

- 提供 Player 抽象，子类化并覆写 choose_move 即可构建对战 bot
- 内置 RandomPlayer，两条内置玩家对战即可验证本地环境
- 支持自博弈实验与强化学习工作流
- 数据文件改编自 Pokemon Showdown 的 js 数据文件

## 适用场景

- 为 Pokemon Showdown 编写对战 bot
- 搭建宝可梦对战的强化学习训练环境
- 在本地服务器上做自博弈实验
- 在 pkmn.bot / vgc.bot 上与其他 bot 测试

## 场景标签

`强化学习` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `poke-env` is a Python library for building scripted agents, self-play
> L11: experiments, and reinforcement learning workflows on
> L52: To build your own bot, subclass `Player` and override `choose_move`. The

## 星数曲线

```mermaid
xychart-beta
    title "hsahovic/poke-env 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-16"]
    y-axis "stars" 540 --> 547
    line [542, 541, 542, 544, 545, 546, 546]
```

2026-11-17 542 → 2026-12-16 546（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `17d8503356a5` · [字段定义](../../DATASET.md)*
