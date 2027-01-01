# RMNO21/daily-tech-digest

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/RMNO21/daily-tech-digest) · 个人维护

**自动生成并发布每日科技与 AI 新闻摘要的 GitHub Actions 项目**

通过定时 GitHub Actions 工作流抓取 Hacker News 热门故事，生成 Markdown 格式每日简报，在 README 展示最新 10 条并按日期归档到 archive/ 目录。抓取脚本 scraper.py 仅用 Python 标准库实现，无 pip 依赖、无 API key、无外部数据库；每条新闻附实时分数、评论数与 HN 讨论链接。用户可 fork 仓库启用 workflow 定时运行，或本地以 python scraper.py 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 定时工作流自动抓取并发布每日摘要
- 纯 Python 标准库实现，无第三方依赖与 API key
- 按日期生成 Markdown 永久归档，可用 Git 检索历史
- fork 后可自定义条目数（TOP_STORIES_COUNT）与 cron 计划

## 适用场景

- 每天自动收到一份 Hacker News 热门科技/AI 新闻简报
- 保留可检索、可链接的新闻历史归档
- fork 后搭建个人定制版新闻摘要服务

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: Keeping up with fast-moving tech and AI news means constantly checking feeds and losing track of past discussions—**
> L93: 2. **Data Aggregation:** `scraper.py` queries the official Hacker News API to retrieve top tech and AI stories.
> L10: - **Zero-Dependency Engine:** Built with the pure Python standard library (`scraper.py`)—no `pip install`, no API k

## 星数曲线

```mermaid
xychart-beta
    title "RMNO21/daily-tech-digest 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-12-20 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3af9f9574240` · [字段定义](../../DATASET.md)*
