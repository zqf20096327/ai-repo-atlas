# muellerberndt/cadence

⭐ 668 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**面向研究者的类脑实时平衡网络 Python 库**

Cadence 是一个 Python 神经网络库，实现持续运行的平衡网络：神经元相互驱动至状态稳定后再读取动作，突触通过两次稳定间的局部差异进行学习，不使用反向传播、冻结权重或上下文窗口；记忆写入多头召回窗口并逐步固化到突触权重。提供 live 持续流接口与 step 教学接口、奖励学习、可生长/嫁接的脑结构及想象功能。README 自述为 alpha 阶段研究软件，语言与世界理解目标仍在进行中。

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

- 无反向传播的局部平衡对比学习机制
- live/step 两种交互接口，支持奖励与教师标签
- 记忆可生长（grow）与区域嫁接（graft）
- 支持 NumPy/CPU、Numba、MLX、PyTorch 多后端

## 适用场景

- 在线持续学习中测试获得、保持与恢复
- 研究平衡传播类局部学习算法
- 构建带工作记忆与召回的循环网络实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L34: The brain settles: its neurons drive each other until their activity comes to rest, the action
> L159: This section maps Cadence onto models you know: which brain corresponds to which

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 633 --> 671
    line [636, 637, 642, 643, 644, 643, 645, 646, 647, 648, 666, 668]
```

2026-11-17 636 → 2026-12-16 668（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `b6e8c8749f83` · [字段定义](../../DATASET.md)*
