# muellerberndt/cadence

⭐ 666 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 组织维护

**从实时经验中在线学习的类脑神经网络 Python 库**

Cadence 是一个基于平衡网络的 Python 库，实现不需反向传播的在线学习：神经元相互驱动直至活动稳定，动作从稳定状态读出，突触依据两次稳定之差局部更新，训练与使用无切换。默认 System 1 提供感知、工作记忆、回忆记忆与联想存储，可选 System 2 递归观察者区域做慢速修正。提供 Brain.compose 构建接口、live/step 两种交互循环、imagine 私有想象、grow/graft 结构扩展。需 Python 3.11+ 与 NumPy，作者标注为 alpha 研究软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 局部可塑性在线学习：无反向传播、无训练/使用切换
- 持续状态与四类记忆（工作轨迹、历史、回忆、联想）
- 可选 System 2 递归观察者区域，与基础区域共享稳定过程
- 可选 Numba/SciPy、Apple MLX、NVIDIA PyTorch 后端

## 适用场景

- 研究 equilibrium propagation 与局部学习机制
- 构建在持续交互流中边运行边学习的智能体
- 在浏览器中演示会看、会动、持续学习的模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L34: The brain settles: its neurons drive each other until their activity comes to rest, the action
> L161: ## For machine-learning readers

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 629 --> 649
    line [630, 636, 637, 642, 643, 644, 643, 645, 646, 647, 648, 648]
```

2026-11-15 630 → 2026-12-14 648（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cf0fab72ba9a` · [字段定义](../../DATASET.md)*
