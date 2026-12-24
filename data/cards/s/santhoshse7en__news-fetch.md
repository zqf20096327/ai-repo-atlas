# santhoshse7en/news-fetch

⭐ 230 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/santhoshse7en/news-fetch) · [官网](https://pypi.org/project/news-fetch/) · 个人维护

**从任意新闻 URL 抽取标题/正文/作者等结构化数据的 Python 库**

news-fetch 将新闻网页解析为结构化数据：标题、正文、Markdown、作者、发布日期、主图与出版方，每个字段附带置信度分数与提取来源标注，支持 strict 模式按置信度阈值拒绝低质量抽取。提供 Python API 与 CLI（单条/批量/JSONL 输出），支持异步抓取、代理轮换、RSS 与 sitemap 发现、磁盘缓存与 RFC 9309 robots.txt 遵循，并内置 MCP 服务器与 agent skill。面向将新闻数据接入管道的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个字段附带置信度分数与来源溯源，strict 模式拒绝弱抽取
- Markdown 输出保留标题、列表、链接、图片、表格与代码
- MCP 服务器（4 个只读工具）与可安装的 agent skill
- RSS/sitemap 发现、代理轮换、异步抓取与磁盘缓存

## 适用场景

- 把新闻文章喂给 RAG 或 LLM 管道作为语料
- 批量抓取新闻站点构建数据集做研究
- 媒体监测场景下按字段置信度过滤低质量抽取

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Turn any news URL into clean, structured data, and know how much to trust it.**
> L12: news-fetch pulls the title, body text, Markdown, authors, publish date, lead image and publisher out of a
> L46: - **AI agents**: an MCP server (`news-fetch mcp`) and an agent skill (`news-fetch skill`)

## 星数曲线

```mermaid
xychart-beta
    title "santhoshse7en/news-fetch 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-24"]
    y-axis "stars" 229 --> 232
    line [231, 230, 230]
```

2026-12-10 231 → 2026-12-24 230（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4dc98772be31` · [字段定义](../../DATASET.md)*
