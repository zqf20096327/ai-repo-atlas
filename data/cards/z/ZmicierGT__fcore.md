# ZmicierGT/fcore

⭐ 28 · Python · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/ZmicierGT/fcore) · 个人维护

**面向量化交易者的金融市场分析与策略回测 Python 框架**

Fcore 是一个仍在开发中的金融市场分析框架：统一获取并缓存多数据源行情到本地数据库，通过子查询组合不同来源的数据列。提供 Classification API（对市场事件分类，如判断买卖信号真伪）与 Regression API，附带自带回测引擎（计入佣金费用、支持多证券组合策略）和基于最新行情的市场筛选（Screening）API，并可生成图形化报告。数据容器使用带标签的 numpy 数组。作者声明不提供开箱即用的策略，仅作为实现和测试自定义策略的工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多数据源统一存取与子查询组合（yfinance 行情 + FMP 市值）
- Classification API 继承 Classifier 类并覆写 prepare 与买卖条件方法即可训练分类模型
- 自带回测引擎：计入佣金费用、支持多证券与组合分组管理
- 数据缓存于本地数据库（默认 sqlite），无需重复抓取

## 适用场景

- 为自定义量化策略训练涨跌概率分类模型
- 对 MA/RSI 等技术分析策略进行含佣金的真实化回测
- 按市值/等权重等规则重组并回测指数组合
- 按 RSI 或 AI 回归标准筛选当前市场中的股票

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L6: - Use an API to ease the development of AI-strategies for financial markets analysis.
> L44: AI API is divided into two parts: The Classification API which allows to classify nearly every market event and The
> L71: Fcore provides an API for backtesting and reporting. Backtests are focused to be as close to the real market action

## 星数曲线

```mermaid
xychart-beta
    title "ZmicierGT/fcore 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `02a3f212b4fb` · [字段定义](../../DATASET.md)*
