# HKUDS/Game-Anything

⭐ 8,202 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把想学的知识变成可玩浏览器游戏的 AI 生成平台**

Game-Anything 通过编码代理将任意学习主题转化为交互式浏览器游戏，内置 22 款覆盖数学、物理、生命科学等 10 个领域的教学游戏，并提供 GameHub 游戏目录。生成流程含设计评审、美术生成（ga art）、自动化验收测试（ga verify，可模拟键盘/触控游玩并检查音频）；同时提供 PettingZoo/VecEnv 接口与 ga arena 用于在相同游戏上训练和评估 RL 策略。安装通过 npm 一条命令完成，要求 Node.js 20.10+ 与 Python 3.10+，支持 native/guided 两种生成模式。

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

- npx 一条命令初始化项目，自动配置 Chromium、Python 环境与 FFmpeg
- ga verify 自动化验收：模拟键鼠/触控游玩、监听音频、检查关卡决策差异
- 提供 PettingZoo/VecEnv 接口与 ga arena，可在游戏上训练并对比 RL 策略
- ga art 提供离线美术资产库与 sprite sheet 生成，可选图像/视频生成服务

## 适用场景

- 把算法、乐理、法学等课程概念做成互动小游戏辅助教学
- 教师用 ga export 把游戏打包成单文件离线分发给学生
- 在生成的游戏环境中训练和对比强化学习策略
- 用编码代理按 native/guided 模式自制学科游戏并上架 GameHub

## 场景标签

`强化学习` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Turn anything you want to learn into an interactive game—with AI.
> L46: Explore these subjects in 22 browser games.
> L82:  **v0.1.3 is on npm — One command, two ways to build a game.** Run `npx --yes game-anything@latest init` in a new f

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 8968
    line [539, 2593, 5008, 5950, 6288, 6611, 7117, 7600, 7891, 8202]
```

2026-12-07 539 → 2026-12-18 8,202（+7,663）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9626153e5857` · [字段定义](../../DATASET.md)*
