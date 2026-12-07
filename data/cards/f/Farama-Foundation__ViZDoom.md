# Farama-Foundation/ViZDoom

⭐ 2,114 · C++ · 推送 2026-12-01 · [GitHub](https://github.com/Farama-Foundation/ViZDoom) · [官网](https://vizdoom.farama.org/) · 组织维护

**基于 Doom 的视觉强化学习研究环境库**

ViZDoom 基于 ZDoom 引擎提供强化学习环境，AI bot 仅凭屏幕缓冲的视觉信息玩 Doom，主要面向机器视觉学习与深度强化学习研究。提供 Python（含 Gymnasium/Gym 封装）与 C++ API，支持单人/多人、同步/异步模式，可获取深度缓冲、音频缓冲、对象标注与游戏内消息，支持自定义场景脚本与回合计录制。跨 Linux/macOS/Windows，通过 pip 安装；音频功能需系统安装 OpenAL，无预编译 wheel 的平台需从源码构建（C++11 编译器、CMake、Boost、SDL2）。原版 Doom 图形不可分发，需用户自备 WAD 文件。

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

- Python（含 Gymnasium/Gym 封装）与 C++ 双 API
- 同步模式单线程可达 7000 帧/秒
- 自动标注帧内可见游戏对象，可访问深度/音频缓冲
- 示例含 PyTorch、TensorFlow、Theano 实现的学习代码

## 适用场景

- 训练仅用屏幕像素输入的强化学习智能体
- 深度强化学习算法的基准实验与教学示例
- 构建自定义视觉学习场景与导航任务

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L4: ViZDoom allows developing AI **bots that play Doom using only visual information** (the screen buffer). It is primar
> L11: - API for Python (including Gymnasium/Gym wrappers) and C++,
> L27: ViZDoom API is **reinforcement learning** friendly (suitable also for learning from demonstration, apprenticeship l

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/ViZDoom 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2101 --> 2116
    line [2102, 2112, 2111, 2113, 2114, 2112, 2111, 2110, 2112, 2113, 2114, 2113, 2115, 2114, 2113, 2114]
```

2026-11-07 2,102 → 2026-12-07 2,114（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b46ac0a249f4` · [字段定义](../../DATASET.md)*
