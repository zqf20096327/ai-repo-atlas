# snowfluke/sentimeter

⭐ 23 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/snowfluke/sentimeter) · [官网](https://sentimeter.my.id) · 个人维护

**基于新闻情绪的印尼股市每日买入建议生成系统**

面向印尼证券交易所（IHSG/IDX）的股票分析系统：爬取 14 个印尼财经新闻门户的文章，调用 Gemini 抽取股票代码并打分情绪与相关性，随后从 Yahoo Finance 获取行情、基本面与三个月价格历史，计算 SMA/ATR/支撑阻力等技术指标，生成带入场价、止损、目标价与最长持有天数的买入建议。仅保存总分≥65 且动作为 BUY 的建议，并通过定时任务每日两次自动运行、跟踪建议后续状态（命中目标/止损/过期）。提供 REST API、React 仪表盘、SSE 日志流，使用 Bun 运行，依赖本地 Antigravity Manager 作为 OpenAI 兼容 LLM 代理。README 声明仅供教育用途，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 步流水线：新闻爬取→Gemini 抽取代码与情绪→行情获取→技术分析→建议生成
- 爬取 14 个印尼财经门户，带速率限制与内容去重
- 定时任务每日两次自动运行，跟踪 pending/entry_hit/target_hit/sl_hit/expired 状态
- 提供 REST API、React 仪表盘与 SSE 实时日志流

## 适用场景

- 每日自动生成印尼股市的候选买入清单与价格目标
- 跟踪历史建议的命中率与止损/目标触发情况
- 通过仪表盘查看情绪、基本面与技术面的综合评分

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A sentiment-based stock trading bot for the Indonesian Stock Exchange (IHSG/IDX). Sentimeter crawls financial news f
> L16: - Recommendation Engine: Generates buy signals with entry price, stop loss, target price, and max hold days
> L280: Only recommendations with overall score >= 65 and action = BUY are saved.

## 星数曲线

```mermaid
xychart-beta
    title "snowfluke/sentimeter 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [24, 23, 23]
```

2026-11-27 24 → 2026-12-26 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b82b43539606` · [字段定义](../../DATASET.md)*
