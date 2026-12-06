# polyrabbit/hacker-news-digest

⭐ 754 · Python · LGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/polyrabbit/hacker-news-digest) · [官网](http://hackernews.betacat.io/) · 个人维护 · 中文 README

**为 Hacker News 首页新闻生成 AI 摘要的静态站点**

一个自动化的 Hacker News 摘要站点：GitHub Actions 定时抓取 HN 首页，用评分算法提取正文，调用 OpenAI API 生成短摘要（失败时回退到本地 Qwen 模型），并配图渲染成静态页面部署到 GitHub Pages。功能含按分数/评论数/时间排序、按分数过滤、每日归档、归档内搜索、RSS 订阅及中文翻译（也由 LLM 完成）。README 未给出本地部署安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 生成短摘要，远程 OpenAI API 为主、本地 Qwen 模型为回退
- 每日归档与归档全文搜索（Cloudflare AI Search）
- RSS 订阅与中文翻译（翻译亦由 LLM 完成）
- 静态站点架构：GitHub Actions 定时构建，托管于 GitHub Pages

## 适用场景

- 快速浏览 Hacker News 首页值得读的内容
- 通过 RSS 在阅读器里订阅 HN 摘要
- 阅读 HN 新闻的中文翻译版本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: Hacker News Summary adds short AI summaries and images to stories
> L42: 1. Parsing the Hacker News page to obtain a list of news articles.
> L46: 4. Generating summaries of the article's content using OpenAI API, or falling back to a local model.

## 星数曲线

```mermaid
xychart-beta
    title "polyrabbit/hacker-news-digest 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-12-06"]
    y-axis "stars" 752 --> 756
    line [754, 753, 754, 755, 754, 755, 754, 754]
```

2026-11-06 754 → 2026-12-06 754（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `13dfdb109099` · [字段定义](../../DATASET.md)*
