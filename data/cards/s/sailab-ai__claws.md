# sailab-ai/claws

⭐ 5 · Python · GPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sailab-ai/claws) · [官网](https://sailab.ai/cloning-atari-worlds/) · 组织维护

**用神经网络克隆 16 款 Atari 游戏的世界模型库**

Claws 提供 16 款 Atari 游戏的学习型世界模型：Transformer 逐帧读取游戏内存变化，仅从状态转移数据学习运行游戏，无需游戏代码与规则。每步将状态提交回离散字节以避免误差累积，README 报告 119 百万次预测中 99.999% 的下一状态准确率。支持在模型内用 PPO 训练智能体后直接迁移到真实游戏（25 款游戏的中位得分达真实环境训练的 101%），并支持在浏览器中实时游玩与编辑神经元。在 Linux、Python 3.12、PyTorch 2.9 下测试，代码与权重为 GPL-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐帧学习游戏内存变化的 Transformer 世界模型，无需游戏代码
- 状态提交回离散字节的机制避免长期漂移
- 模型内 PPO 训练的智能体可直接迁移到真实 Atari 游戏
- 模型可在浏览器中实时游玩并编辑神经元观察行为变化

## 适用场景

- 在学到的世界模型中训练强化学习智能体再迁移到真实游戏
- 交互式研究世界模型的内部表示与失败模式
- 复现从数据采集到世界模型训练的完整流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  Cloning Atari Worlds. Sixteen Atari games, each running in a neural world model
> L15: exact.** A Transformer watches a game's memory change, frame by frame, and learns to run it. No game code, no rules
> L30: Ten million steps of PPO inside the network, then straight into the real game, with no fine-tuning. Across 25 games

## 星数曲线

```mermaid
xychart-beta
    title "sailab-ai/claws 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `93b3c7132ec0` · [字段定义](../../DATASET.md)*
