# hyhmrright/StockAI

⭐ 15 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hyhmrright/StockAI) · [官网](https://github.com/hyhmrright/StockAI/releases/latest) · 个人维护 · 中文 README

**本地运行的 AI 美股与 A 股投研桌面应用**

基于 Tauri 2 的单机桌面应用，汇聚美股与 A 股的新闻、行情、基本面与资金流数据，在其上提供三级 AI 分析：新闻情绪扫描、13 位投资大师 agent 各自按其框架给出的分析并汇合成共识评级、以及带可点击引用来源的财报问答。另含量化评分、自然语言选股、策略回测、K 线图表、持仓与自选股跟踪，数据存本地 SQLite。模型由用户自备 API key 或本地 Ollama，分析需显式点击触发，项目本身不托管、不代理任何服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 位投资大师 agent 分析与共识评级聚合，运行前显示 LLM 调用次数
- 带引用来源的财报/新闻问答面板，PDF 导入保留页边界
- 自然语言选股、量化评分与策略回测（含费用、滑点、手续费配置）
- 行情/K线/基本面/资金流多数据源冗余回退（腾讯/东财/新浪/Yahoo）

## 适用场景

- 在本地对美股与 A 股做新闻情绪与基本面 AI 分析
- 用自然语言筛选满足条件的 A 股并查看量化评分
- 跟踪自己持仓的市值与盈亏，记录分析历史
- 针对财报和新闻提问并获得带引用的回答

## 场景标签

`金融量化` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: **An AI equity research desk that runs on your own machine.** StockAI gathers live news, prices, fundamentals and m
> L29: - **Sentiment scan** — collects recent news for a ticker and returns a bullish / bearish ratio with colour-coded fa
> L37: - **Quant score (1–100)** — a technical + fundamental composite, blended with a valuation read and pulled toward ne

## 星数曲线

```mermaid
xychart-beta
    title "hyhmrright/StockAI 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-21", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0fc7d16980c0` · [字段定义](../../DATASET.md)*
