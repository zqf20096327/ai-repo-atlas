# HKUDS/Game-Anything

⭐ 9,142 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把想学的知识变成可玩浏览器游戏的教育工具**

Game-Anything 提供一个 CLI 脚手架：运行 npx init 建立项目后，由用户的编码 agent 按描述生成可在浏览器运行的互动学习游戏，内置 Native/Guided 两种生成模式、游戏验证与回放测试工具（ga verify/ga arena/ga shots），并配套 GameHub 资产库与 22 个示例游戏。要求 Node.js 20.10+ 与 Python 3.10+，安装器自动配置 Chromium、隔离 Python 环境与 FFmpeg。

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

- 一句话描述经编码 agent 生成可玩浏览器游戏，支持 Native/Guided 双模式
- 38 个专用 Skills 与原生 MCP 工具构成游戏生成 harness
- 30 个可编辑游戏组件、Three.js 3D 场景与 84 个离线资产
- 提供 ga verify/ga arena/ga shots 等验证、回放与评测 CLI

## 适用场景

- 把算法、乐理、法学等概念做成互动游戏来学习
- 让编码 agent 生成并自动验证一个新游戏
- 从 GameHub 资产库改编现有游戏场景与组件
- 用 PettingZoo/VecEnv 环境做 agent 策略评测

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7:  npx --yes game-anything@latest init
> L76: - **2026-12-21** 🚀 **Game-Anything v0.1.4 — From one sentence to a playable game.** We've rebuilt the game creation
> L112:  **v0.1.3 is on npm — One command, two ways to build a game.** Run `npx --yes game-anything@latest init` in a new 

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 10002
    line [539, 2593, 5008, 5950, 6288, 6611, 7117, 7600, 7891, 8202, 8362, 8509, 8663, 8847, 9026, 9142]
```

2026-12-07 539 → 2026-12-24 9,142（+8,603）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `e99ad4a28f2b` · [字段定义](../../DATASET.md)*
