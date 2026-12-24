# stefan-jansen/machine-learning-for-trading

⭐ 22,686 · Jupyter Notebook · MIT · 推送 2026-12-21 · [GitHub](https://github.com/stefan-jansen/machine-learning-for-trading) · [官网](https://ml4trading.io) · 个人维护

**量化交易 ML 书籍配套代码：27 章与 9 个案例研究**

Stefan Jansen《Machine Learning for Trading》第三版的全书代码仓库，覆盖 27 章与 9 个贯穿性案例研究（ETF、加密永续、日内股票、期权、外汇、期货等）。代码围绕六个自维护的 PyPI 库（ml4t-data 到 ml4t-live）组织成端到端工作流：数据获取、特征工程、建模、诊断评估、事件驱动回测与实盘部署。每章目录配有 notebook 实现指南，数据层使用 Polars，所有章节提供可复现 Docker 环境。第二版代码需通过 git 切换到 second-edition 分支获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.2 天,年发版 5,17 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)

## 能力要点

- 六个自发布 PyPI 库覆盖数据→信号→模型→评估→回测→实盘六阶段
- 9 个案例研究用同一流程贯穿多资产类别
- 数据层基于 Polars，章节随可复现 Docker 环境发布
- 防泄漏设计：时间戳分组切分、Deflated Sharpe Ratio、next_bar 执行模式

## 适用场景

- 按章节跟随书籍学习 ML 交易策略的完整流程
- 将案例研究流程套用到自己的市场数据上做回测
- 了解从策略研究到实盘部署的工作流设计

## 场景标签

`金融量化` `强化学习` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: The code for *Machine Learning for Trading, 3rd Edition* by
> L28: ## The Six Libraries
> L30: The notebooks in this repository do not reimplement the pipeline chapter by chapter. They call six

## 星数曲线

```mermaid
xychart-beta
    title "stefan-jansen/machine-learning-for-trading 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21944 --> 22753
    line [22011, 22053, 22079, 22099, 22106, 22118, 22158, 22187, 22210, 22241, 22254, 22276, 22291, 22320, 22333, 22344, 22353, 22368, 22389, 22404, 22424, 22486, 22541, 22588, 22636, 22660, 22686]
```

2026-11-25 22,011 → 2026-12-24 22,686（+675）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e8702278f519` · [字段定义](../../DATASET.md)*
