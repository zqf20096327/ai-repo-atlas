# paperswithbacktest/pwb-toolbox

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/paperswithbacktest/pwb-toolbox) · [官网](https://paperswithbacktest.com/) · 组织维护

**给量化开发者提供数据集与回测工具的系统性交易工具箱**

paperswithbacktest Python 包，为系统性交易策略开发提供数据加载、回测与实盘执行工具：datasets 模块覆盖股票、加密货币、外汇、债券等多资产类别数据（含分钟级 parquet 分片与 Fama-French 因子），backtesting 模块在 Tradewind/backtrader 引擎上运行策略模拟，execution 模块对接 Interactive Brokers 与 CCXT 经纪商实盘下单。数据访问需 PWB API key 或 Hugging Face 令牌，本地缓存按内容哈希去重、容量可配。提供 pip 安装，要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多资产类别数据集加载：债券、商品、加密货币、ETF、外汇、指数、股票
- backtrader API 兼容的回测构建块，默认运行于 Tradewind 引擎
- 对接 Interactive Brokers 与 CCXT 的实盘执行助手
- 多级本地磁盘缓存（API 分片、预处理结果、期权链）按内容哈希去重

## 适用场景

- 下载并加载历史行情数据开发与回测交易算法
- 用回测构建块模拟策略并分析绩效
- 通过 Interactive Brokers 或 CCXT 将策略接入实时交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: The `paperswithbacktest` package (import name `pwb`; formerly `pwb-toolbox`, import `pwb_toolbox`) is designed to pr
> L48: The `pwb.datasets` module offers to load datasets for different asset classes, such as bonds, commodities, cryptocu
> L74: The `pwb.backtesting` module offers simple building blocks for running Backtrader simulations.

## 星数曲线

```mermaid
xychart-beta
    title "paperswithbacktest/pwb-toolbox 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 81 --> 87
    line [82, 83, 84, 83, 86, 86]
```

2026-11-08 82 → 2026-12-08 86（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c36de33477e6` · [字段定义](../../DATASET.md)*
