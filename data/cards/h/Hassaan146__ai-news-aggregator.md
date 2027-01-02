# Hassaan146/ai-news-aggregator

⭐ 17 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Hassaan146/ai-news-aggregator) · [官网](https://ai-news-aggregator-weld.vercel.app) · 个人维护

**聚合164个AI新闻源、为用户生成个性化摘要的应用**

全栈 AI 新闻聚合产品：抓取 164 个网站与 36 个 YouTube 频道的 RSS 源，存入 PostgreSQL，用 LLM 生成摘要并按用户的来源、内容类型与关键词优先级排序，通过 React 仪表盘展示，支持账户、Stripe 结账与每日邮件投递。LLM 推荐使用 Groq（openai/gpt-oss-120b），Gemini 可作回退；LLM 不可用时降级为确定性排序/摘要。仪表盘有回看窗口（默认72小时）与摘要条数（默认10条）的上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取 164 个网站源与 36 个 YouTube 频道的 AI 内容
- LLM 摘要 + 按用户优先级的个性化排序
- LLM 不可用时回退到确定性排序/摘要
- 支持账户、Stripe 结账与每日邮件投递

## 适用场景

- 每天收到按自己关注点排序的 AI 新闻摘要邮件
- 在仪表盘上按选定来源与关键词浏览 AI 动态
- 跟踪 AI 研究论文、政策与安全类来源的更新

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: AI News Aggregator is a full-stack AI news product that scrapes trusted AI
> L9: summaries with an LLM, ranks them against user priorities, and exposes the
> L21: - Ranks digest rows according to each user's selected sources, content types,

## 星数曲线

```mermaid
xychart-beta
    title "Hassaan146/ai-news-aggregator 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-30 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3bf5a075e978` · [字段定义](../../DATASET.md)*
