# muellerberndt/cadence

⭐ 669 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**类脑实时平衡网络 Python 库：边运行边本地学习**

Cadence 是一个 Python 库，实现受生物学启发的实时稳定（settling）神经网络：信号在双向连接的区域间往复直至活动收敛，动作从收敛状态读出；每个突触从两次稳定之差中局部更新，无反向传播、无固定权重、无上下文窗口。记忆先写入多头召回窗口，再巩固进突触权重。面向机器学习研究者与强化/在线学习实验者，通过 Brain.compose 组装大脑，支持 live/step 两种交互循环、奖励学习、教师标签、记忆增长与嫁接、私有想象推演。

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

- 无反向传播的局部学习：自由相与扰动相的对比给出突触更新（equilibrium propagation 式机制）
- 运行时持续学习与记忆：工作痕迹、听觉历史、召回存储四种记忆，可 grow/graft 扩展
- 可选 Apple MLX 与 NVIDIA PyTorch GPU 后端，Web 端经 Pyodide 以 WebAssembly 运行
- 提供浏览器 Web demos、完整文档、API 参考与论文

## 适用场景

- 研究在线/持续学习与平衡传播类学习算法
- 构建随交互终身学习的具身小大脑（感知—联想—动作）
- 在同一任务上对比本库与反向传播网络的习得行为与总计算量

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn while they live. Animal and human brains learn
> L34: The brain settles: its neurons drive each other until their activity comes to rest, the action
> L162: `Brain.compose(..., arousal=True)`, then `brain.live(observation, reward=...)` for

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 634 --> 672
    line [637, 642, 643, 644, 643, 645, 646, 647, 648, 666, 668, 669]
```

2026-11-18 637 → 2026-12-17 669（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f5e01ccac92c` · [字段定义](../../DATASET.md)*
