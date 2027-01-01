# zachisit/july-backtester

⭐ 52 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zachisit/july-backtester) · 个人维护

**美股策略回测引擎：蒙特卡洛与 Walk-Forward 验证**

面向 Python 3.10+ 的美股股票策略回测引擎：对全部历史数据运行策略，执行 1,000 路径蒙特卡洛模拟与 Walk-Forward Analysis，输出含 Sharpe、Calmar、胜率与 SPY/QQQ 超额表现的汇总表及 PDF 报告（权益曲线、回撤、VIX 状态热图）。支持逐时/分钟级 K 线、点时无幸存者偏差的指数成分池、多种仓位管理与数据质量校验。数据源支持 Polygon、Norgate、Yahoo Finance、Databento、本地 CSV/Parquet，用 Yahoo 免 API key。通过 git clone 源码安装，策略以装饰器注册插件式接入。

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

- 1,000 路径蒙特卡洛（含块自举）与 Walk-Forward Analysis 判别过拟合
- 点时（point-in-time）无幸存者偏差的 S&P 500 / Nasdaq 100 成分池回测
- 装饰器注册策略插件，支持依赖注入（SPY/VIX）与额外标的
- 日内 K 线回测与 PDF tearsheet 报告输出

## 适用场景

- 在模拟盘前对美股策略做历史压力测试
- 用无幸存者偏差的指数成分池验证策略入场信号
- 把交易记录导出为机器学习可用的数据集
- 私有策略目录与公共仓库分离管理

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: Tests trading strategies against full historical US equity data, runs 1,000-path Monte Carlo simulation and Walk-For
> L3: > A professional-grade Python engine for stress-testing US equity strategies with Monte Carlo simulation and Walk-Fo
> L240:    pip install -r requirements.txt     # or: pip install databento==0.93.0

## 星数曲线

```mermaid
xychart-beta
    title "zachisit/july-backtester 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 54
    line [30, 31, 36, 38, 39, 38, 40, 41, 42, 43, 44, 45, 47, 49, 50, 52, 52]
```

2026-12-02 30 → 2027-01-01 52（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `4bc595d121f4` · [字段定义](../../DATASET.md)*
