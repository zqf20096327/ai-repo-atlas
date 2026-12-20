# HKUDS/Game-Anything

⭐ 8,509 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**用 AI 把想学的知识生成可玩的浏览器游戏**

Game-Anything 是一个 agent 原生的学习游戏生成平台：用户提出学习主题，由编码助手（agent）以 Native 或 Guided 两种模式设计并构建交互式浏览器游戏，内置 `ga` CLI 提供素材库（art studio/art assemble）、验证（ga verify 模拟真实键鼠/触屏试玩）、单文件导出、竞技场评测（ga arena）等环节；自带 22 个学科游戏目录 GameHub，并支持 PettingZoo/VecEnv 接口供强化学习策略在同一批游戏上训练与评测。安装需 Node.js 20.10+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 npx 一条命令初始化项目，自动配置 Chromium、隔离 Python 环境与 FFmpeg
- Native/Guided 两种游戏生成模式，生成过程共享本地试玩链接
- `ga verify` 以真实按键与触屏试玩、监听声音来检查游戏可玩性
- 提供 PettingZoo 并行环境与 VecEnv 适配器，RL 策略可在生成的游戏上训练评测

## 适用场景

- 把算法、乐理、法学等概念做成课堂可玩的交互游戏
- 教师将游戏导出为单文件离线分发给学生
- 在生成的游戏环境中训练与对比强化学习策略
- 为 GameHub 目录贡献与自定义学科游戏

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L9:  Turn anything you want to learn into an interactive game—with AI.
> L88:  **v0.1.3 is on npm — One command, two ways to build a game.** Run `npx --yes game-anything@latest init` in a new f
> L103:  Agents train on the same games: held-out tasks now differ from the training ones, so a policy that only memorizes

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 9306
    line [539, 2593, 5008, 5950, 6288, 6611, 7117, 7600, 7891, 8202, 8362, 8509]
```

2026-12-07 539 → 2026-12-20 8,509（+7,970）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `d1fbf8d09d60` · [字段定义](../../DATASET.md)*
