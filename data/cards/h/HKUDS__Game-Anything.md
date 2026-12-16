# HKUDS/Game-Anything

⭐ 7,600 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把想学的知识用 AI 生成可玩的浏览器教育游戏**

Game-Anything 提供一个 npm 安装器与 ga 命令行工具：用户向编码助手描述学习目标，由 agent 生成规则中嵌入知识点的浏览器游戏，覆盖数学、物理、生命科学、经济等 21 个学科的 21 款游戏，托管在 GameHub 平台。工具含原生/引导两种生成模式、美术素材库（84 个离线素材）、ga verify 游戏自动化检查、单文件导出供教师分发。同一批游戏也是 RL 环境（AGX），供 agent 训练与对战。要求 Node.js 20.10+ 与 Python 3.10+。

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

- npx 一条命令初始化，自动配置 Chromium、Python 环境、音频检查与 FFmpeg
- 原生（Native）与引导（Guided）两种游戏生成模式
- ga verify 按真实游玩检查键盘/触控、音效与关卡决策
- 游戏兼作 RL 训练环境，含 held-out 任务与 Verifiers 适配器

## 适用场景

- 把算法、乐理等抽象概念做成游戏来学习
- 教师生成单文件离线游戏发给学生
- 让自己的 agent 在游戏竞技场里训练对战

## 场景标签

`代码生成` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L9:  Turn anything you want to learn into an interactive game—with AI.
> L105:  Describe your learning goal to your AI coding assistant. With Game-Anything, it turns the goal into a browser gam
> L118: Every game is also an environment where AI agents train under the same rules. See AI Practice.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 8306
    line [539, 2593, 5008, 5950, 6288, 6611, 7117, 7600]
```

2026-12-07 539 → 2026-12-16 7,600（+7,061）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `ff85ffad9b69` · [字段定义](../../DATASET.md)*
