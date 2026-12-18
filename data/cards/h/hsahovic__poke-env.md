# hsahovic/poke-env

⭐ 548 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/hsahovic/poke-env) · [官网](https://poke-env.readthedocs.io/) · 个人维护

**宝可梦 Showdown 对战机器人与 RL 实验的 Python 接口库**

poke-env 是一个 Python 库，用于在 Pokemon Showdown 平台上构建脚本化 agent、自博弈实验和强化学习工作流。要求 Python >= 3.10 并访问一台 Showdown 服务器，本地开发推荐自建服务器（可加 --no-security 关闭限流）。用户通过继承 Player 类并重写 choose_move 实现自定义 bot，内置 RandomPlayer 可直接运行两个 bot 对战验证环境。文档与示例托管在 Read the Docs，多个已发表的对战 bot 项目基于该库构建。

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

- 通过继承 Player 并重写 choose_move 构建自定义 bot
- 内置 RandomPlayer 用于本地对战验证
- 支持自博弈实验与强化学习工作流
- 数据文件改编自 Pokemon Showdown 的 js 数据文件

## 适用场景

- 训练强化学习 bot 在 Pokemon Showdown 天梯对战
- 运行自博弈实验评估对战策略
- 构建脚本化对战机器人与人类或其他 bot 对战

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: `poke-env` is a Python library for building scripted agents, self-play
> L11: experiments, and reinforcement learning workflows on
> L12: Pokemon Showdown.

## 星数曲线

```mermaid
xychart-beta
    title "hsahovic/poke-env 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-17", "2026-12-18"]
    y-axis "stars" 540 --> 548
    line [542, 541, 542, 544, 545, 546, 547, 547]
```

2026-11-19 542 → 2026-12-18 547（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4873ea2288ea` · [字段定义](../../DATASET.md)*
