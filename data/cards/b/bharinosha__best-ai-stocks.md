# bharinosha/best-ai-stocks

⭐ 198 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bharinosha/best-ai-stocks) · [官网](https://bharinosha.github.io/best-ai-stocks/) · 个人维护

**给美股 AI 标的打分排序的开源命令行选股筛选器**

以纯 Python 标准库实现的 CLI 排序器：按增长 30%、盈利能力 25%、动量 25%、估值 20% 四个百分位权重对美股 AI 相关股票打分，输出 markdown 表格或 JSON 并标注每只标的的主要驱动因素。内置 16 只股票的快照数据，离线运行、无需 API key；用户可向 data/ai_stocks.csv 追加行或通过 --csv 传入自定义标的。README 声明仅供教育参考，非投资建议。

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

- 四个百分位加权打分：growth 30%/profitability 25%/momentum 25%/valuation 20%
- 内置 16 标的快照，离线运行，无需 API key
- 输出 markdown 表格或 JSON（--json/--csv）
- 纯标准库实现（core.py），git clone 即用

## 适用场景

- 快速查看打包清单中 AI 股票的量化排名
- 把自选股票池加入 CSV 做同口径打分
- 教学场景演示机械打分筛选逻辑

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: - Ranks US AI stocks on four percentiles: growth 30% · profitability 25% · momentum 25% · valuation 20%
> L19: - Bundled 16-name snapshot — works offline, no API key
> L43: **What are the best AI stocks right now?** — The ranker's answer is `best_ai_stocks rank --top 10` — a mechanical s

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/best-ai-stocks 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 218
    line [6, 102, 199, 198]
```

2026-12-18 6 → 2026-12-22 198（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bbed0bc49992` · [字段定义](../../DATASET.md)*
