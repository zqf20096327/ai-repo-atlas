# itzik123/ClashRoyaleAi

⭐ 41 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/itzik123/ClashRoyaleAi) · 个人维护

**为 RL 研究提供的 C++ 皇室战争模拟器与训练栈**

用 C++17 重建皇室战争对战机制的确定性模拟器：单核约 10 ms 跑完一场比赛，可 7–20 µs 分叉局面做前瞻搜索。引擎经 pybind11 暴露为 Python 扩展，其上提供 Gymnasium 环境、13,977 维观测、循环 PPO（CNN+LSTM）训练栈、基于搜索的教师对手与 PFSP 自博弈联赛；另含屏幕视觉感知管线与离线回放查看器。面向强化学习研究者与游戏 AI 爱好者；项目自述 agent 尚未击败高水平人类玩家。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性 C++ 引擎：约 10 ms/场，fork 局面 7–20 µs
- 循环 PPO（CNN+LSTM，1.85M 参数）+ PFSP 自博弈联赛与 Elo
- 搜索型教师对手与决策时前瞻搜索、专家迭代蒸馏
- 视觉感知管线将实时屏幕对局读入模拟器

## 适用场景

- 大规模自博弈强化学习训练与课程学习实验
- 在模拟器中做前瞻搜索与策略蒸馏研究
- 通过屏幕视觉把真实对局接入模拟器做状态估计
- 用回放查看器审查训练对局与候选出牌预测

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L43: The engine is the core of the project. On top of it sit a complete RL training
> L66: - A Gymnasium environment with a
> L70: - **Recurrent PPO** (CNN + LSTM, 1.85M parameters). Actions are chosen in two

## 星数曲线

```mermaid
xychart-beta
    title "itzik123/ClashRoyaleAi 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 24 --> 42
    line [25, 26, 27, 28, 30, 31, 32, 33, 34, 36, 38, 40, 39, 41, 41]
```

2026-11-06 25 → 2026-12-06 41（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6d28e6c66b22` · [字段定义](../../DATASET.md)*
