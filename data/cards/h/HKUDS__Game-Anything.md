# HKUDS/Game-Anything

⭐ 8,362 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把想学的知识点转成可玩的浏览器小游戏（AI 生成）**

通过 npx 一条命令初始化的项目脚手架，配合编码助手由 agent 生成互动式教育游戏：用户给出学习主题，agent 按 Native（自主设计玩法）或 Guided（用户逐步确认机制与美术）两种模式产出可玩场景，并提供 ga verify（真实试玩校验键盘/触控/音频）、ga art（素材生成与组装）、ga arena（多策略对比评测）、ga export（单文件导出）等 CLI。安装器自动配置 Chromium、隔离 Python 环境、音频检查与 FFmpeg。要求 Node.js 20.10+ 与 Python 3.10+，MIT 许可。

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

- 一条 npx 命令初始化，自动配置 Chromium、Python 环境与 FFmpeg
- Native / Guided 两种 agent 生成模式，含早期试玩链接预览
- ga verify 以真实试听试玩校验游戏，ga arena 支持 agent 策略对比评测
- 附 22 个浏览器游戏组成的 GameHub 目录与离线素材库

## 适用场景

- 把算法、乐理、法学等知识点做成可试玩的课堂小游戏
- 教师一键导出单文件游戏分发给学生离线游玩
- 用 PettingZoo/VecEnv 接口在相同游戏环境里训练与对比 RL 策略
- 社区共建学科游戏目录并发布模组

## 场景标签

`代码生成` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L9:  Turn anything you want to learn into an interactive game—with AI.
> L86:  **v0.1.3 is on npm — One command, two ways to build a game.** Run `npx --yes game-anything@latest init` in a new f
> L103: - **2026-12-10** 🎨 **Design before templates, generated art by default, and three more coding agents** — A one-lin

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 9144
    line [539, 2593, 5008, 5950, 6288, 6611, 7117, 7600, 7891, 8202, 8362]
```

2026-12-07 539 → 2026-12-19 8,362（+7,823）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0e090305b83a` · [字段定义](../../DATASET.md)*
