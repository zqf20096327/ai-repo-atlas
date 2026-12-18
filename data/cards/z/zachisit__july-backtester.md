# zachisit/july-backtester

⭐ 44 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zachisit/july-backtester) · 个人维护

**美股策略回测引擎：蒙特卡洛与 Walk-Forward 验证**

面向美股股票策略的 Python 回测引擎：对历史数据运行策略，执行 1,000 路径蒙特卡洛模拟与 Walk-Forward Analysis 以区分真实超额与过拟合，输出含 Sharpe、Calmar、胜率、WFA 判定与 SPY/QQQ 超额的汇总表及 PDF 报告。支持时点无幸存者偏差指数成分池（S&P 500 / Nasdaq 100）、日内分钟级 K 线、多种仓位管理、数据质量校验与 ML 可用的交易导出。数据源含 Polygon、Norgate、Yahoo Finance、本地 CSV/Parquet，Yahoo 路径免 API key。通过 git clone 源码安装，策略以装饰器注册即被引擎发现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,000 路径蒙特卡洛模拟（含 block-bootstrap）与 Walk-Forward Analysis
- 时点（point-in-time）无幸存者偏差的 S&P 500 / Nasdaq 100 成分池
- 日内 1H/4H/5/15/30 分钟 K 线回测与指标年化
- 五种数据源，Yahoo Finance 路径免 API key 即可运行

## 适用场景

- 检验美股策略是否存在过拟合而非真实超额
- 用无幸存者偏差的历史成分池复现指数级回测
- 基于本地 Parquet/CSV 数据离线回测自定义策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: Tests trading strategies against full historical US equity data, runs 1,000-path Monte Carlo simulation and Walk-For
> L158: Drop a `.py` file in `custom_strategies/` and decorate your function with `@register_strategy`. The engine discove

## 星数曲线

```mermaid
xychart-beta
    title "zachisit/july-backtester 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 11 --> 47
    line [14, 15, 16, 17, 20, 24, 25, 26, 27, 30, 31, 36, 38, 39, 38, 40, 41, 42, 43, 44, 44]
```

2026-11-19 14 → 2026-12-18 44（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `21023a7666c5` · [字段定义](../../DATASET.md)*
