# ariaesm/news-sentiment-trader

⭐ 3 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/ariaesm/news-sentiment-trader) · 个人维护

**用 LLM 或词典给财经新闻打分并回测信号的研究流水线**

一个 Python 研究流水线：摄入 JSON/CSV/RSS/Atom 新闻，按 YAML 关键词表标注到 ticker，用 LLMScorer（OpenAI 兼容 /chat/completions，含重试与 sha256 缓存）或离线 LexiconScorer 打分，按日聚合后计算前后收益相关、lead-lag、事件研究，并执行带交易成本、严格无前视时序的回测，输出 Markdown 报告与图表。面向做量化研究的个人，README 明确声明它是研究工具而非交易机器人，自带数据为合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 与离线词典两种打分器共用同一 SentimentScorer 协议
- 严格无前视回测：新闻归属发布后首个收盘，测试验证时序正确性
- LLM 结果按 sha256(model+headline) 落盘缓存，重跑零 API 调用
- 仅依赖 numpy、pandas、scipy、matplotlib、PyYAML，60 个离线测试

## 适用场景

- 验证新闻情绪是否领先股价/币价变动
- 学术或个人研究中做情绪因子的事件研究与回测
- 用本地 Ollama 模型在无 API 成本下批量打分新闻标题

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: `news-sentiment-trader` is a small, honest research pipeline. It scores financial headlines
> L12: *leads* returns. It then backtests a simple sentiment signal with strict
> L15: It's a research tool, not a trading bot.

## 星数曲线

```mermaid
xychart-beta
    title "ariaesm/news-sentiment-trader 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2c98ed799514` · [字段定义](../../DATASET.md)*
