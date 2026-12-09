# daniloaleixo/NeuroEvolutionMarketTrader

⭐ 34 · Jupyter Notebook · MIT · 推送 2026-12-06 · [GitHub](https://github.com/daniloaleixo/NeuroEvolutionMarketTrader) · 个人维护

**神经进化股票交易 agent：遗传算法进化网络生成买卖信号**

以神经进化方式训练 EUR/USD 交易 agent：遗传算法在 Gym 式市场环境中进化 256 个神经网络、共 100 代，输入为 OHLC 价格、RSI/MACD 等技术指标与预训练 CNN 买卖/持有分类器信号；最优基因组可通过 Flask 预测 API 提供（仅支持 EURUSD）。技术栈固定为 TensorFlow 1.15/Keras 2.2.4 等旧版本，推荐 Docker 运行；提供 Jupyter 研究笔记本训练 CNN 与进化 agent、用 Backtrader 回测。README 声明回测未计佣金与点差，属研究项目而非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遗传算法进化 256 个网络 × 100 代，按模拟市场盈利作为适应度
- 集成预训练 CNN 买/卖/持有分类器与多周期 RSI/MACD 特征
- Flask 预测 API：输入 347 根 K 线返回下一个动作
- 提供训练、进化、回测三个 Jupyter 研究笔记本

## 适用场景

- 研究神经进化在交易策略中的应用与复现实验
- 在自己的 EUR/USD K 线数据上回测进化后的 agent
- 通过 API 获取给定 K 线序列的买卖动作

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: A genetic algorithm breeds a population of 256 neural networks for 100 generations.
> L36: Most trading bots are trained by backpropagation. This one uses **neuroevolution**: the network weights are searche
> L56: Each network trades in a Gym-style market environment. The fitness function (`SimpleProfit`) rewards profit over a 

## 星数曲线

```mermaid
xychart-beta
    title "daniloaleixo/NeuroEvolutionMarketTrader 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-21", "2026-12-09"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-10 33 → 2026-12-09 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `2ec90de6c0fe` · [字段定义](../../DATASET.md)*
