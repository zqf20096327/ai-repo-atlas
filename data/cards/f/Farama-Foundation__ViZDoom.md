# Farama-Foundation/ViZDoom

⭐ 2,114 · C++ · 推送 2026-12-19 · [GitHub](https://github.com/Farama-Foundation/ViZDoom) · [官网](https://vizdoom.farama.org/) · 组织维护

**基于 Doom 的视觉强化学习研究环境，面向 RL 研究者**

ViZDoom 基于 ZDoom 引擎构建强化学习环境，AI bot 仅通过屏幕缓冲等视觉信息游玩 Doom，主要面向机器视觉学习与深度强化学习研究。提供 Python（含 Gymnasium/Gym 封装）与 C++ 双 API，支持单人/多人、同步/异步模式，可访问深度缓冲、音频缓冲、游戏对象自动标注与回合录制。自定义场景可通过可视化编辑器与 ACS 脚本创建；原始 Doom 素材不可分发，需用户自备 WAD 文件或使用 Freedoom。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python（含 Gymnasium/Gym 封装）与 C++ API
- 同步模式单线程最高 7000 帧/秒，安装包仅数 MB
- 提供深度缓冲、音频缓冲、对象自动标注与回合录制
- 支持自定义场景（可视化编辑器、ACS 脚本）与多人模式

## 适用场景

- 深度强化学习算法在视觉输入下的训练与基准测试
- 从像素学习的消融与对比实验环境搭建
- 基于 Doom 的 RL 竞赛与研究平台复现

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L6: ViZDoom allows developing AI **bots that play Doom using only visual information** (the screen buffer). It is primar
> L13: - API for Python (including Gymnasium/Gym wrappers) and C++,
> L29: ViZDoom API is **reinforcement learning** friendly (suitable also for learning from demonstration, apprenticeship l

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/ViZDoom 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2109 --> 2116
    line [2112, 2111, 2110, 2112, 2113, 2114, 2113, 2115, 2114, 2113, 2114, 2113, 2114, 2114]
```

2026-11-20 2,112 → 2026-12-19 2,114（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bec7f0d8c31f` · [字段定义](../../DATASET.md)*
