# mattjhawken/deep-rl-trading

⭐ 14 · Python · 推送 2026-12-07 · [GitHub](https://github.com/mattjhawken/deep-rl-trading) · 个人维护

**基于 transformer 深度强化学习的股票交易 agent**

用 PyTorch 实现的交易 agent：以深度 Q 学习（DQN）结合 encoder 型 transformer 架构，在股票行情数据上通过训练 episode 学习交易策略。README 提供克隆仓库、建虚拟环境、pip 安装依赖后运行 main.py 的流程，并列出三类可配置参数：transformer 模型参数（嵌入维度、层数、注意力头数、dropout 等）、强化学习参数（折扣因子、经验回放容量、ε-greedy 探索参数、目标网络更新频率等）与交易参数（股票代码列表、交易手续费、交易周期）。作者声明该项目本非面向公众使用，代码注释与组织程度有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 深度 Q 学习 + encoder 型 transformer 的 PyTorch 实现
- 提供模型、强化学习、交易三类参数的配置说明
- 训练过程支持环境渲染可视化开关
- 训练好的模型可按 model_name 保存/加载

## 适用场景

- 训练 transformer-DQN 模型学习股票交易策略
- 研究强化学习在金融市场上的应用
- 作为深度强化学习项目的学习参考代码

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains a trading agent that leverages deep-Q learning (RL) and an encoder-based transformer, built
> L28: To run the agent and start training, use the following command:

## 星数曲线

```mermaid
xychart-beta
    title "mattjhawken/deep-rl-trading 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-06 14 → 2026-12-10 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c9f9d46e143` · [字段定义](../../DATASET.md)*
