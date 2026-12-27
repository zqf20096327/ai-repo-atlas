# HKUDS/Game-Anything

⭐ 9,544 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把想学的知识变成可玩的浏览器小游戏**

一个 agent 驱动的游戏化学习工具：用一句话描述想学的知识，由编码代理调用内置 Skills 与 MCP 工具生成可在浏览器中运行的互动游戏，知识嵌入游戏规则而非被动测验。提供 Native/Guided 两种构建模式、GameHub 资产库（22 个学科分类浏览器游戏与可复用组件）、`ga` CLI 用于开发/测试/在线联机/打包 RL 环境任务。安装需 Node.js 20.10+ 与 Python 3.10+，初始化器会配置 Chromium、隔离 Python 环境与 FFmpeg。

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

- 一句话生成可玩的浏览器游戏（Native/Guided 双模式）
- GameHub 提供 22 个覆盖 10 大学科的现成游戏与可复用组件
- ga CLI 支持游戏测试、bug 复现、在线联机与 RL 环境打包
- 统一 38 个专业 Skills 库与原生 MCP 工具供代理调用

## 适用场景

- 把算法、乐理、法证等概念变成互动小游戏来学习
- 让编码代理生成并试玩自己设计的游戏
- 把游戏打包成 PettingZoo/VecEnv 任务用于强化学习实验

## 场景标签

`强化学习` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9:  Turn anything you want to learn into an interactive game—with AI.
> L88: - **2026-12-21** 🚀 **Game-Anything v0.1.4 — From one sentence to a playable game.** We've rebuilt the game creation
> L122:  **v0.1.3 is on npm — One command, two ways to build a game.** Run `npx --yes game-anything@latest init` in a new 

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 19 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 10444
    line [539, 2593, 5008, 5950, 6288, 6611, 7117, 7600, 7891, 8202, 8362, 8509, 8663, 8847, 9026, 9142, 9286, 9414, 9544]
```

2026-12-07 539 → 2026-12-27 9,544（+9,005）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `908337d95ea4` · [字段定义](../../DATASET.md)*
