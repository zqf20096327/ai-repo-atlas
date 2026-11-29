# muellerberndt/cadence

⭐ 645 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**从实时经验中学习的类脑神经网络 Python 库**

Cadence 是一个 Python 库，实现持续运行的平衡态网络：神经元相互驱动至活动收敛，动作从收敛状态读取，每个突触依据两次收敛之差做局部更新，无反向传播、无训练/使用切换。默认 System 1 提供感知、记忆、可塑性与动作；可选 System 2 添加观察者区域做自我观察与慢速修正。通过 pip 安装，支持 NumPy CPU、Numba 加速、MLX 与 PyTorch 后端，README 标注其为 alpha 研究软件。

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

- 局部可塑性的持续学习：无反向传播、无训练/推理切换
- 工作痕迹、历史、回忆与联想四种记忆，支持 grow/graft 扩展与移植
- 私有想象接口在不改写实时记忆与状态下检查响应
- 多后端：NumPy CPU、Numba、Apple MLX、PyTorch CUDA、Pyodide WebAssembly

## 适用场景

- 研究持续/在线学习与平衡传播机制
- 构建需要边运行边学习的交互式智能体
- 在浏览器中体验看、动、玩的实时学习演示

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L34: The brain settles: its neurons drive each other until their activity comes to rest, the action
> L54: failed and cheap stable operation are work in progress; Cadence is alpha research software.

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 434 --> 664
    line [455, 457, 456, 457, 458, 453, 572, 617, 624, 625, 630, 636, 637, 642, 643, 644, 643, 645, 645]
```

2026-10-27 455 → 2026-11-29 645（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bc9883a097cb` · [字段定义](../../DATASET.md)*
