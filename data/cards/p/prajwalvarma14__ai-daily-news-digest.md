# prajwalvarma14/ai-daily-news-digest

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/prajwalvarma14/ai-daily-news-digest) · 个人维护

**用 Python、Groq 与 GitHub Actions 自动生成每日新闻简报**

自动化新闻聚合项目：按描述信息，由 Python 脚本抓取新闻源，经 Groq 托管的 llama-3.3-70b-versatile 模型处理，通过 GitHub Actions 定时运行，生成按主题分类的每日简报（含执行摘要、主题占比统计图、分类新闻列表）。README 内容即为该流水线的一次输出样例：45 条新闻、13 个来源，覆盖 Business/General/Sports 等分类，来源含 NDTV、Times of India、BBC News 等。README 中未包含安装与配置说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 定时自动运行，无需本地部署
- 使用 Groq 托管的 llama-3.3-70b-versatile 模型处理新闻
- 输出含执行摘要、主题占比饼图与分类新闻列表
- 聚合 13 个新闻来源、每日 45 条报道

## 适用场景

- 自动生成每日新闻简报并发布到仓库
- 按主题分类浏览多条新闻源的当天报道
- 作为 LLM+定时任务自动化流水线的参考实现

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Edition:** December 19, 2026 · 01:36 PM IST &nbsp;|&nbsp; **Stories:** 45 &nbsp;|&nbsp; **Sources:** 13 &nbsp;|&nb

## 星数曲线

```mermaid
xychart-beta
    title "prajwalvarma14/ai-daily-news-digest 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7bd9d94c397e` · [字段定义](../../DATASET.md)*
