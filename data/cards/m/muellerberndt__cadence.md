# muellerberndt/cadence

⭐ 648 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**从实时经验中在线学习的类脑神经网络 Python 库**

Cadence 是一个 Python 库，提供持续运行的平衡态神经网络：连接以局部可塑性规则在线更新，无反向传播，训练与使用不分离。内置工作记忆、召回记忆、联想存储与注意力等组件，支持奖励学习、教师标注、脑区生长/嫁接与私有想象推演，可选递归观察者区域（System 2）。通过 pip 安装，需要 Python 3.11+ 和 NumPy，可选 Numba/SciPy、MLX 或 PyTorch 加速。作者标注为 alpha 研究软件。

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

- 局部可塑性在线学习，无反向传播、无训练/使用切换
- 工作记忆、召回记忆与联想存储等组件可组合与后装（grow/graft）
- 支持奖励学习、教师标注与私有想象推演
- CPU NumPy 运行，可选 Numba/MLX/PyTorch 后端

## 适用场景

- 研究持续学习与局部学习机制的实验
- 构建在线适应的循环/平衡态网络模型
- 在浏览器演示中观察会持续学习的脑模型行为

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L229: |Hardware|GPU tensors|NumPy float64 on the CPU, with Numba where installed; a new brain takes a CUDA (torch) or Ap
> L54: failed and cheap stable operation are work in progress; Cadence is alpha research software.

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 12 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-13"]
    y-axis "stars" 623 --> 650
    line [625, 630, 636, 637, 642, 643, 644, 643, 645, 646, 647, 648]
```

2026-11-14 625 → 2026-12-13 648（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2deda9d1d242` · [字段定义](../../DATASET.md)*
