# bharinosha/best-ai-stocks

⭐ 102 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bharinosha/best-ai-stocks) · [官网](https://bharinosha.github.io/best-ai-stocks/) · 个人维护

**量化选股 CLI：按四因子给美国 AI 股打分排名**

纯 Python 标准库实现的 CLI 排名/筛选工具：对内置的 16 只美国 AI 股票快照按增长 30%、盈利 25%、动量 25%、估值 20% 四个百分位加权打分排名，输出 markdown 表格、JSON 或 CSV，并给出每只股票的主驱动因子。离线可用、无需 API key；用户可通过编辑 data/ai_stocks.csv 或传入 --csv 添加股票。README 声明仅供教育与信息用途，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四因子百分位加权排名：growth 30% / profitability 25% / momentum 25% / valuation 20%
- 内置 16 只股票快照，离线运行且无需 API key
- 输出 markdown 表格、JSON 或 CSV，含每只股票的 top driver
- core.py 纯标准库实现，仅一个 rank 命令

## 适用场景

- 快速查看一组美国 AI 股票的量化排名
- 导出 JSON/CSV 结果做进一步分析
- 自定义股票清单做机械打分筛选

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13:  Best AI stocks — open-source ranker and screener. No API key.
> L17: - Ranks US AI stocks on four percentiles: growth 30% · profitability 25% · momentum 25% · valuation 20%
> L51: Educational and informational use only. Not investment advice.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3c7f4d1ba8c7` · [字段定义](../../DATASET.md)*
