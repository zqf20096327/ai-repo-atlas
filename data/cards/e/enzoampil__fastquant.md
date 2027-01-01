# enzoampil/fastquant

⭐ 1,768 · Jupyter Notebook · MIT · 推送 2026-12-12 · [GitHub](https://github.com/enzoampil/fastquant) · 组织维护

**量化交易者用 3 行代码回测与优化交易策略**

Python 库，提供股票（Yahoo Finance、菲律宾证交所）与加密货币（Binance）历史数据获取，以及以 3 行代码完成交易策略回测与参数网格搜索优化。内置 RSI、SMAC、EMAC、MACD、布林带等策略库，支持新闻情绪策略与自定义预测列回测（示例使用 Prophet 预测），并支持多策略 OR 组合。通过 pip 安装，亦提供 Docker 容器运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 行代码完成策略回测，支持迭代器参数自动网格搜索
- 内置 9 种策略库（RSI/SMAC/EMAC/MACD/布林带/情绪/自定义等）
- get_stock_data/get_crypto_data 直接拉取股票与加密行情数据
- custom 列可回测任意模型（如 Prophet）生成的预测

## 适用场景

- 回测股票或加密货币交易策略的收益表现
- 对策略参数做自动化网格搜索优化
- 将机器学习模型的预测结果作为指标进行回测

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: **fastquant** allows you to easily backtest investment strategies with as few as 3 lines of python code. Its goal is
> L16: 2. Backtest and optimize trading strategies with only 3 lines of code
> L99: |Custom Prediction Strategy|custom|`upper_limit`, `lower_limit`, `custom_column`|

## 星数曲线

```mermaid
xychart-beta
    title "enzoampil/fastquant 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1765 --> 1769
    line [1766, 1767, 1766, 1767, 1768, 1768]
```

2026-12-14 1,766 → 2027-01-01 1,768（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `cc3fe5cf555b` · [字段定义](../../DATASET.md)*
