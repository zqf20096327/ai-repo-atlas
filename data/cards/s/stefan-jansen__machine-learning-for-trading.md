# stefan-jansen/machine-learning-for-trading

⭐ 22,210 · Jupyter Notebook · MIT · 推送 2026-12-03 · [GitHub](https://github.com/stefan-jansen/machine-learning-for-trading) · [官网](https://ml4trading.io) · 个人维护

**《Machine Learning for Trading》第三版全书配套代码：从数据到实盘**

Stefan Jansen 所著《Machine Learning for Trading》第三版的配套代码仓库，覆盖 27 章、9 个贯穿全书的案例研究（ETF、加密永续、日内股票、期权、外汇、期货等），围绕从数据基础设施、策略研究、部署到监控的端到端 ML4T 工作流组织。数据层采用 Polars，每章提供可复现 Docker 环境，建模栈含 PyTorch、LightGBM、Optuna、Plotly。内容新增生成式 AI（SEC 文件 RAG、Graph RAG、多智能体研究系统）、因果 ML、强化学习执行与合成金融数据等章节。需配合书籍使用。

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

- 27 章、9 个案例研究沿同一管线从原始数据走到部署评估
- 每章提供可复现 Docker 环境，数据层迁移到 Polars
- 覆盖生成式 AI（SEC RAG、Graph RAG、多智能体系统）与因果 ML、强化学习
- 含实盘交易系统对接（Interactive Brokers、Alpaca、QuantConnect）

## 适用场景

- 跟随书籍章节复现量化交易策略研究与回测代码
- 搭建从数据源到部署监控的 ML 交易研究工作流
- 学习 SEC 文件 RAG、合成金融数据生成等新方法的实现
- 通过案例研究对比同一管线在不同资产类别上的表现

## 场景标签

`金融量化` `RAG` `强化学习` · 领域:知识与检索

## 证据(README 行号)

> L7: The code for *Machine Learning for Trading, 3rd Edition* by
> L58: - **Generative AI**: retrieval-augmented generation grounded in SEC filings, knowledge graphs and Graph RAG, and
> L130: One directory per chapter, each opening with a guide that maps the chapter's sections onto the

## 星数曲线

```mermaid
xychart-beta
    title "stefan-jansen/machine-learning-for-trading 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 21467 --> 22277
    line [21653, 21666, 21534, 21756, 21776, 21788, 21796, 21808, 21815, 21826, 21840, 21865, 21891, 21907, 21920, 21934, 21960, 22011, 22053, 22079, 22099, 22106, 22118, 22158, 22187, 22210]
```

2026-11-01 21,653 → 2026-12-04 22,210（+557）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4fa44b6d13b6` · [字段定义](../../DATASET.md)*
