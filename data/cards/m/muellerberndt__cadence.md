# muellerberndt/cadence

⭐ 646 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**在线局部学习的类脑平衡网络 Python 库：边运行边学习**

一个 Python 库，实现持续学习的平衡态神经网络：神经元相互驱动至活动收敛（settle），动作从收敛态读取，每个突触由两次 settle 之差做局部更新，无反向传播、无训练/使用切换。默认 System 1 含感知、工作记忆、回忆存储与联想记忆；可选 System 2 递归观察者区域做慢速校正。提供 Brain.compose/live/step/grow/graft/imagine 等接口，另附浏览器在线演示与文档。声明为 alpha 研究软件，Python 3.11+ 与 NumPy 必需，Numba/SciPy 可选提速。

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

- 局部可塑性学习：free/nudged 两阶段对比更新，无反向传播与时间回传
- 持续状态与记忆：工作轨迹、历史、回忆与联想记忆，支持 grow/graft 组合大脑
- imagine 提供不改动在线记忆与随机状态的私有推演
- 后端可选：NumPy/CPU、Numba、Apple MLX、PyTorch CUDA、Pyodide/WebAssembly

## 适用场景

- 研究在线/持续学习与平衡传播类学习机制
- 构建边交互边学习的具身智能体（机械臂、游戏环境）
- 在无 GPU 条件下用 NumPy 在 CPU 上运行小型神经网络实验

## 场景标签

 · 领域:机器学习/神经网络研究

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L34: The brain settles: its neurons drive each other until their activity comes to rest, the action
> L161: ## For machine-learning readers

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 434 --> 665
    line [457, 458, 453, 572, 617, 624, 625, 630, 636, 637, 642, 643, 644, 643, 645, 646, 646]
```

2026-11-01 457 → 2026-12-04 646（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c9d81335bdd6` · [字段定义](../../DATASET.md)*
