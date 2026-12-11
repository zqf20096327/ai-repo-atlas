# Farama-Foundation/ViZDoom

⭐ 2,114 · C++ · 推送 2026-12-08 · [GitHub](https://github.com/Farama-Foundation/ViZDoom) · [官网](https://vizdoom.farama.org/) · 组织维护

**基于 Doom 的视觉强化学习研究环境库**

ViZDoom 基于 ZDoom 引擎构建强化学习环境，AI bot 仅凭屏幕缓冲的视觉信息玩 Doom，主要面向机器视觉学习与深度强化学习研究。提供 Python（含 Gymnasium/Gym 封装）与 C++ 双 API，支持单人/多人、同步/异步模式，可自动标注画面中的游戏物体，访问深度缓冲、音频缓冲与游戏内消息，支持录屏与自定义场景编写。安装以 pip 为主，源码构建需 C++11/CMake/Boost/SDL2；音频功能需 OpenAL。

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

- 仅凭屏幕缓冲的视觉信息进行强化学习
- Python（Gymnasium/Gym 封装）与 C++ 双 API，多平台
- 自动标注与分类画面中的游戏对象，支持深度/音频缓冲访问
- 自定义场景创建与示例（PyTorch/TensorFlow/Theano 学习示例）

## 适用场景

- 做视觉强化学习算法的基准实验
- 构建基于像素输入的游戏 AI bot
- 教学与课程中的 RL 环境演示

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L6: ViZDoom allows developing AI **bots that play Doom using only visual information** (the screen buffer). It is primar
> L13: - API for Python (including Gymnasium/Gym wrappers) and C++,
> L29: ViZDoom API is **reinforcement learning** friendly (suitable also for learning from demonstration, apprenticeship l

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/ViZDoom 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2109 --> 2116
    line [2112, 2111, 2113, 2114, 2112, 2111, 2110, 2112, 2113, 2114, 2113, 2115, 2114, 2113, 2114, 2114]
```

2026-11-12 2,112 → 2026-12-11 2,114（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `68b5417a0309` · [字段定义](../../DATASET.md)*
