# Farama-Foundation/ViZDoom

⭐ 2,119 · C++ · 推送 2026-12-27 · [GitHub](https://github.com/Farama-Foundation/ViZDoom) · [官网](https://vizdoom.farama.org/) · 组织维护

**基于 Doom 的视觉强化学习环境，供研究者训练评估智能体**

ViZDoom 是基于 ZDoom 引擎构建的强化学习环境，智能体通过视觉观测玩 Doom。提供 Python（含 Gymnasium/Gym 包装器）与 C++ 双 API，支持单人/多人、同步/异步模式，可访问深度缓冲、音频缓冲、物体自动标注等观测，并支持自定义场景、回合录制与游戏内时间缩放。Farama 基金会维护；音频功能需系统安装 OpenAL；无兼容 wheel 时需从源码构建（C++11、CMake、Boost、SDL2）。原始 Doom 图形资源不可分发，需用户自备 WAD 文件。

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

- 提供 Python（含 Gymnasium 包装器）与 C++ 双 API
- 支持 Linux/macOS/Windows，覆盖 x86-64 与 AArch64
- 同步模式单线程最高每秒 7000 帧，体积数 MB
- 自动标注画面中可见游戏物体，可访问深度/音频缓冲

## 适用场景

- 训练基于像素输入的强化学习智能体
- 构建自定义 Doom 场景做 RL 实验或基准
- 开展多智能体或从示范学习研究

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L13: ViZDoom lets you train and evaluate agents that play Doom using visual observations. It provides Python and C++ API
> L22: - API for Python (including Gymnasium/Gym wrappers) and C++,
> L38: ViZDoom API is **reinforcement learning** friendly (suitable also for learning from demonstration, apprenticeship l

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/ViZDoom 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2112 --> 2120
    line [2113, 2115, 2114, 2113, 2114, 2113, 2114, 2115, 2116, 2117, 2118, 2119, 2119]
```

2026-11-30 2,113 → 2026-12-29 2,119（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `022f1ff6297c` · [字段定义](../../DATASET.md)*
