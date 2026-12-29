# lithegreat/sts2-ai

⭐ 3 · C# · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/lithegreat/sts2-ai) · 个人维护 · 中文 README

**《杀戮尖塔2》游戏内 AI 顾问与自动出牌模组及联机 RL 训练管线**

面向《杀戮尖塔2》玩家的游戏内模组（Sts2AiAutoPlay），在本地运行模型，提供走法建议（Advisor）、自动战斗与全程自动模式，通过 F7–F10 热键与可拖拽的 10 语言 HUD 控制；内置 6 个单人角色与 2/3/4 人联机协作的 SpireNet v2.2 权重，只读取屏幕可见信息。另面向训练者提供自动化协作训练循环、盲评估与浏览器仪表盘。玩家无需 Python/GPU，订阅 Steam 创意工坊或运行打包发布中的安装脚本即可；训练者路径需 Windows 11/WSL2、.NET 9 SDK、Python 3.12 与 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 6 个单人角色与联机协作模式的 SpireNet v2.2 模型
- 联机时读取队友可见手牌与投票，仅操控己方座位
- 仅使用屏幕可见信息，不读取随机数、牌堆顺序或未揭示事件
- 包含自动化协作训练循环、盲评估与实时浏览器仪表盘

## 适用场景

- 在《杀戮尖塔2》中获得走法建议或让 AI 自动打完整局
- 与朋友联机协作游玩时使用 AI 出牌模型
- 在本地用 GPU 训练并评估新的协作模型权重

## 场景标签

`强化学习` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: An in-game **AI advisor & auto-play mod (`Sts2AiAutoPlay`)** and open-source **multiplayer co-op AI training pipelin
> L15: - **Zero Setup for Players**: Runs locally inside the game—no Python, GPU, or external tools needed. Includes a dra
> L33: Requires Windows 11 or WSL2, `.NET 9 SDK` (`global.json`), Python 3.12 (`.venv`), and an NVIDIA GPU for training.

## 星数曲线

```mermaid
xychart-beta
    title "lithegreat/sts2-ai 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `de0c2d2b53fb` · [字段定义](../../DATASET.md)*
