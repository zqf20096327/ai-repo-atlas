# austin-starks/Deep-RL-Stocks

⭐ 182 · Python · 推送 2026-11-28 · [GitHub](https://github.com/austin-starks/Deep-RL-Stocks) · [官网](https://nexustrade.io/) · 个人维护

**用深度强化学习对股市进行交易训练与测试的研究库**

基于 Xiong et al. 股票交易论文的深度强化学习实现：将 DDPG 替换为 Twin-Delayed DDPG，并支持同时交易多只股票。通过 git clone 下载源码后运行 python main.py 即可训练测试，默认支持标普 500 与纳斯达克成分股，其他股票可用 collect_data.ipynb 下载数据。作者附论文链接，并在 Results 部分报告所有实验模型均未显著跑赢买入持有策略，结果对权重初始化高度敏感。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Twin-Delayed DDPG 实现，支持多只股票同时交易
- 默认支持标普 500 与纳斯达克成分股
- 提供 collect_data.ipynb 扩展自定义股票数据
- 附带完整论文与实验结果图表，含负面结果报告

## 适用场景

- 复现论文中的强化学习股票交易实验
- 在不同股票上训练 TD3 智能体进行回测
- 研究状态、奖励函数与网络架构对训练稳定性的影响

## 场景标签

`强化学习` `金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: This repository intends to leverage the power of Deep Reinforcement Learning for the Stock Market. The algorithm is 
> L20: python main.py

## 星数曲线

```mermaid
xychart-beta
    title "austin-starks/Deep-RL-Stocks 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 177 --> 183
    line [178, 179, 180, 181, 182, 182]
```

2026-11-30 178 → 2026-12-26 182（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ddd2f7980834` · [字段定义](../../DATASET.md)*
