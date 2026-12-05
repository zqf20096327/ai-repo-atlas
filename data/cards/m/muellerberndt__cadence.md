# muellerberndt/cadence

⭐ 646 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**在运行中持续学习的类脑神经网络 Python 研究库**

Cadence 是一个 Python 库，实现持续运行的平衡态神经网络：连接在运行过程中局部更新，无反向传播，也无训练/使用切换。默认 System 1 提供感知、工作记忆、回忆存储、奖励学习与贪心动作输出；可选 System 2 通过观察者区域做递归反馈。提供 Brain.compose 构建、live/step 交互循环、imagine 想象、grow/graft 结构扩展与保存续跑，依赖 NumPy，alpha 阶段研究软件。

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

- 无反向传播的局部学习：free/nudged 两阶段对比更新每个突触
- 持续状态与多种记忆（工作轨迹、历史、回忆、关联存储）
- brain.grow/graft 在已训练大脑上添加或移植区域
- 可选递归观察者区域（System 2）与想象轨迹检查

## 适用场景

- 研究在线/局部学习机制并与其他模型对比
- 构建在持续交互流中边行动边学习的智能体
- 在机器人、游戏等环境中试验奖励驱动的适应

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L229: |Hardware|GPU tensors|NumPy float64 on the CPU, with Numba where installed; a new brain takes a CUDA (torch) or Ap

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 434 --> 665
    line [458, 453, 572, 617, 624, 625, 630, 636, 637, 642, 643, 644, 643, 645, 646, 646]
```

2026-11-02 458 → 2026-12-05 646（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d1a6af7ef6d4` · [字段定义](../../DATASET.md)*
