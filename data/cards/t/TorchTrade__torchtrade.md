# TorchTrade/torchtrade

⭐ 431 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/TorchTrade/torchtrade) · [官网](https://torchtrade.github.io/torchtrade.io/) · 组织维护

**量化交易者/研究者用 RL 训练算法交易策略的模块化框架**

基于 TorchRL 构建的算法交易机器学习框架，目标是让 RL 方法在交易中易于部署。支持在线 RL、离线 RL、基于模型的 RL 等方法，内置 PPO/DQN/IQL/GRPO/DSAC/CTRL 等算法示例；提供离线回测环境（单资产与多资产组合）与接入 Alpaca、Binance、Bitget、Bybit、OKX 的实盘环境。也支持规则策略作为基线，以及以本地或前沿 LLM 作为交易 actor，含 LLM 工具调用与 GRPO/SAO 微调本地 LLM actor。需 Python 3.11+，CUDA 可选；Polymarket 环境当前仅支持 paper trading。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供离线回测与 Alpaca/Binance/Bitget/Bybit/OKX 实盘交易环境
- 内置 PPO、DQN、IQL、GRPO、DSAC、CTRL 训练示例，Hydra 配置切换环境
- 支持 GPT-4o-mini 或本地 LLM 作为交易 actor，含工具调用与 GRPO/SAO 微调
- 提供预处理的 OHLCV 数据集与多时间帧观察、组合管理环境

## 适用场景

- 在历史 OHLCV 数据上回测训练 PPO/IQL 等交易策略
- 通过交易所 API 将 RL 策略部署到加密货币实盘/模拟盘
- 用本地或前沿 LLM 作为交易决策 actor 并进行微调
- 做多资产组合配置策略并与 UBAH/UCRP/OLMAR 基线比较

## 场景标签

`金融量化` `强化学习` `微调` · 领域:学习与行业

## 证据(README 行号)

> L21: **A machine learning framework for algorithmic trading built on TorchRL.**
> L23: TorchTrade's goal is to provide accessible deployment of RL methods to trading. The framework supports various RL m
> L29: - 🤖 **Multiple RL Algorithms** - PPO, DQN, IQL, GRPO, DSAC, CTRL implementations

## 星数曲线

```mermaid
xychart-beta
    title "TorchTrade/torchtrade 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 427 --> 433
    line [428, 429, 430, 429, 430, 431, 432, 431, 431]
```

2026-11-25 428 → 2026-12-24 431（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0b088a8ed925` · [字段定义](../../DATASET.md)*
