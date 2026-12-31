# stefan-jansen/machine-learning-for-trading

⭐ 22,840 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/stefan-jansen/machine-learning-for-trading) · [官网](https://ml4trading.io) · 个人维护

**给量化交易者提供机器学习交易流程的书与配套代码库**

《Machine Learning for Trading》第三版的配套仓库：六个按工作流阶段划分的 Python 包（数据、特征工程、模型、诊断、回测、实盘部署）发布在 PyPI 上，可脱离书籍独立使用；仓库按章节组织 notebook，覆盖九个市场的案例研究，并配套 Docker 环境、Jupytext 格式的代码与读者 Discord 社区。书籍本身不在仓库内，部分案例需要真实算力或授权数据。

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

- 六个可独立安装的 Python 包覆盖数据到实盘部署全流程（ml4t-data 至 ml4t-live）
- 24 个市场数据源统一接口与九个市场的端到端案例
- 内置防前视偏差、防泄漏、Deflated Sharpe Ratio 等量化研究防护机制
- 提供 Docker 环境与预计算结果，可选跳过重训

## 适用场景

- 按书籍章节复现机器学习交易策略的完整流程
- 使用 ml4t 系列包搭建自己的量化研究管线
- 学习回测中的多重检验与过拟合防护方法

## 场景标签

`金融量化` `强化学习` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: ML4T is six Python packages, one per stage of that workflow, and the book that derives them. The
> L87: One directory per chapter, each opening with a guide that maps the chapter's sections onto the
> L91: Beyond the end-to-end process, this edition adds deep time-series architectures (PatchTST,

## 星数曲线

```mermaid
xychart-beta
    title "stefan-jansen/machine-learning-for-trading 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 22090 --> 22908
    line [22158, 22187, 22210, 22241, 22254, 22276, 22291, 22320, 22333, 22344, 22353, 22368, 22389, 22404, 22424, 22486, 22541, 22588, 22636, 22660, 22686, 22705, 22723, 22736, 22766, 22812, 22840]
```

2026-12-02 22,158 → 2026-12-31 22,840（+682）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a740d613063a` · [字段定义](../../DATASET.md)*
