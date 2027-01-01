# Farama-Foundation/ViZDoom

⭐ 2,120 · C++ · 推送 2026-12-29 · [GitHub](https://github.com/Farama-Foundation/ViZDoom) · [官网](https://vizdoom.farama.org/) · 组织维护

**基于 Doom 的强化学习研究环境，供训练视觉智能体**

ViZDoom 是基于 ZDoom 引擎的强化学习环境，智能体通过视觉观察学习游玩 Doom，提供 Python（含 Gymnasium/Gym wrapper）与 C++ 双 API。支持单人与多人、异步/同步模式，可自定义分辨率与渲染参数，提供深度缓冲、音频缓冲、物体自动标注、屏幕外渲染、回合录制等接口，允许用脚本语言创建自定义场景。三平台可用，pip 安装提供预编译 wheel，无 wheel 时需从源码构建。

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

- Python（Gymnasium wrapper）与 C++ 双 API
- 单人/多人、异步/同步模式，异步模式可缩放游戏时间
- 深度缓冲、音频缓冲、可见物体自动标注等多模态观察接口
- 示例含 PyTorch、TensorFlow、Theano 实现

## 适用场景

- 训练以像素为输入的视觉强化学习智能体
- 构建多智能体对战/协作实验环境
- 创建自定义 Doom 场景做模仿学习或逆强化学习研究

## 场景标签

`强化学习` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: ViZDoom lets you train and evaluate agents that play Doom using visual observations. It provides Python and C++ API
> L38: ViZDoom API is **reinforcement learning** friendly (suitable also for learning from demonstration, apprenticeship l

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/ViZDoom 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2112 --> 2121
    line [2115, 2114, 2113, 2114, 2113, 2114, 2115, 2116, 2117, 2118, 2119, 2120, 2120]
```

2026-12-02 2,115 → 2027-01-01 2,120（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `441364179b1a` · [字段定义](../../DATASET.md)*
