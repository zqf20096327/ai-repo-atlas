# santhoshse7en/news-fetch

⭐ 231 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/santhoshse7en/news-fetch) · [官网](https://pypi.org/project/news-fetch/) · 个人维护

**新闻文章结构化提取库：标题/正文/作者/日期/图片带置信度**

Python 库与 CLI，从任意新闻 URL 提取标题、正文、Markdown、作者、发布日期、主图与出版方，每个字段附带置信度分数和提取来源（og:title、json-ld 等），支持 strict 模式按置信度阈值拒绝弱提取。提供批量抓取（JSONL 输出）、代理轮换、RSS/sitemap 发现、异步抓取、Playwright 渲染回退、SQLite 磁盘缓存与 RFC 9309 robots.txt 遵循。仅四个小依赖，无 API key。README 给出从 newspaper3k 迁移的对照示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个字段附带置信度分数与提取来源，支持 strict 模式按阈值拒绝弱提取
- 正文渲染为 Markdown，保留标题/列表/链接/表格/代码块
- 批量抓取按 URL 输出错误详情，支持代理池轮换与异步（httpx）
- RSS 与 sitemap 发现、SQLite 缓存、robots.txt 遵循、Playwright 渲染回退

## 适用场景

- 把新闻文章喂给 RAG 和 LLM 管道做语料准备
- 媒体监控场景批量抓取并记录每条抓取失败原因
- 构建新闻数据集与研究爬取
- 从 newspaper3k 迁移到维护中的替代实现

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: news-fetch pulls the title, body text, Markdown, authors, publish date, lead image and publisher out of a
> L34: **Good for:** feeding articles into RAG and LLM pipelines, media monitoring, news datasets and research
> L52: - **Confidence scores and provenance** for every field, plus a `strict=True` mode that rejects weak extractions

## 星数曲线

```mermaid
xychart-beta
    title "santhoshse7en/news-fetch 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 230 --> 232
    line [231, 231]
```

2026-12-10 231 → 2026-12-11 231（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3b766584c7ba` · [字段定义](../../DATASET.md)*
