# Nishok-Rajkumar/market-dashboard

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Nishok-Rajkumar/market-dashboard) · [官网](https://nishok-rajkumar.github.io/market-dashboard/) · 个人维护

**免费自动更新的印度股市仪表盘，含 AI 每日简报**

StockVerse 是一个面向印度股市的自更新仪表盘：每个交易日通过 GitHub Actions 从 NSE、Yahoo Finance 和免费 RSS 抓取数据，由开源权重 LLM 生成约 150 字的英文每日简报，发布为 GitHub Pages 静态网站。页面包含 FII/DII 资金流与 F&O 持仓、市场广度评分、27 个行业指数轮动图、Nifty 期权数据、热力图、公司行为与新闻聚合。无服务器、无订阅；AI 部分可选，缺 Groq key 时降级为规则生成。仅供学习用途，明确声明非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日由开源权重 LLM（gpt-oss-120b / Llama on Groq）从当日数据与头条生成约 150 字简报
- FII/DII 现金流与 F&O 持仓（30+ 会话历史）、市场广度 0-100 健康分
- RRG 风格的 27 个 NSE 行业指数轮动图与 Nifty/Bank Nifty 期权 OI 数据
- GitHub Actions 定时运行 + Timekeeper 补偿机制，发布为无服务器静态站点

## 适用场景

- 每天快速了解印度市场的资金流、广度与行业轮动
- 学习 Nifty 期权 PCR、max pain 等指标的含义与用法
- 用 GitHub Actions 搭建自己的免费行情仪表盘
- 查看 IPO 日历与拆股、送股等公司行为对价格的影响

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **A free, self-updating dashboard for the Indian stock market — built to learn how the market works.**
> L41: - **AI brief:** Groq free tier (open-weights models); falls back to OpenRouter's free models, then to rule-based se

## 星数曲线

```mermaid
xychart-beta
    title "Nishok-Rajkumar/market-dashboard 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `211e080b7432` · [字段定义](../../DATASET.md)*
