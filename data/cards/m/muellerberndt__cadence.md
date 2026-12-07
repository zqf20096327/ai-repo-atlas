# muellerberndt/cadence

⭐ 646 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**类脑持续学习神经网络 Python 库：边运行边本地学习**

Cadence 是一个 Python 库，实现持续运行的平衡态神经网络：通过自由/受扰两阶段 settle 的对比进行局部学习，无反向传播，训练与使用不分阶段。默认 System 1 提供感知、记忆、可塑性与动作，可选 System 2 递归观察者区域做慢速修正。支持 live 在线学习与 step 教师标注两种循环，记忆可事后生长（grow/graft）。状态为 NumPy float64 CPU 运行为主，可选 PyTorch CUDA 或 MLX 后端。README 明示这是 alpha 阶段研究软件，部分能力（世界预测、局部修复）仍在开发中。面向机器学习研究者与构建实验性学习系统的开发者。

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

- 无反向传播的平衡态对比学习，运行中持续学习
- live/step 两种交互循环，支持奖励与教师标注
- 记忆可事后生长（grow）与区域移植（graft）
- 可选 CUDA（PyTorch）、Apple MLX 与 Pyodide/WebAssembly 后端

## 适用场景

- 研究在线学习与平衡传播等非反向传播机制
- 构建需要持续适应环境的智能体实验
- 在浏览器中运行交互式演示（Pyodide）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L34: The brain settles: its neurons drive each other until their activity comes to rest, the action
> L53: describes the installed package. Integrated learned world prediction, repair localized to what

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 434 --> 665
    line [453, 572, 617, 624, 625, 630, 636, 637, 642, 643, 644, 643, 645, 646, 646]
```

2026-11-07 453 → 2026-12-07 646（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f12b14d21858` · [字段定义](../../DATASET.md)*
