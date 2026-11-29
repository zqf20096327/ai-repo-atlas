# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.pfund.ai) · 组织维护

**面向个人交易者的 ML 算法交易框架：回测到实盘一体**

Python 算法交易框架，覆盖向量化回测、事件驱动回测、模拟交易、实盘交易与机器学习训练工作流。支持以 DataFrame 为中心的交易流程，原生使用 ML 模型与特征工程，且与具体 ML 框架无关（ML-framework agnostic）；提供 LEGO 式策略/模型组合机制，切换回测与实盘只需改一行代码。支持股票（Interactive Brokers）与加密（Bybit、Binance 等）场所，当前多场所功能标注为进行中或待办。README 明确声明该库在 0.1.0 发布前不可用，且仅供教育与研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 向量化与事件驱动两种回测模式，支持 tick/秒/分钟级数据
- ML-framework agnostic：可用自有框架训练模型并接入交易
- LEGO 式策略与模型组合，策略可嵌套策略、模型可嵌套模型
- 回测切换实盘仅需将 BacktestEngine 改为 TradeEngine

## 适用场景

- 回测并迭代开发量化交易策略后部署实盘
- 在策略中接入机器学习模型并做超参数调优
- 同时覆盖股票与加密货币的多场所交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L20:  pfund is an open-source Python algorithmic trading framework
> L31: PFund (/piː fʌnd/), which stands for "**Personal Fund**", is an **algo-trading framework** designed for using **mac
> L36: - [x] Supports machine learning models, features, technical analysis indicators

## 星数曲线

```mermaid
xychart-beta
    title "PFund-Software-Ltd/pfund 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-29"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-10-27 68 → 2026-11-29 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `661124cdf0da` · [字段定义](../../DATASET.md)*
