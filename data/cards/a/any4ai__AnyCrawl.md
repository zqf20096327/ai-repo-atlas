# any4ai/AnyCrawl

⭐ 3,642 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/any4ai/AnyCrawl) · [官网](https://anycrawl.dev) · 组织维护

**把网页转成 LLM 可用数据并提取结构化 SERP 的爬虫**

Node.js/TypeScript 实现的爬取工具包，提供三类 API：单页抓取（scrape）、全站遍历（crawl）、批量抓取与搜索结果页（SERP）提取。抓取引擎可选 cheerio（静态解析）、playwright 或 puppeteer（JS 渲染，自托管默认经 CloakBrowser 启动）；支持 HTTP/SOCKS 代理、缓存控制、GeoIP 时区解析。内置 LLM 抽取功能，可将页面内容转成 JSON，并支持经 OpenAI 兼容接口配置模型。以 API 服务形式运行，支持 Docker Compose 或单容器部署，启用鉴权时用 pnpm 生成 Bearer API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SERP 抓取、单页抓取、全站遍历与批量 URL 任务四类端点
- cheerio/playwright/puppeteer 三种引擎，JS 渲染页面经 CloakBrowser 运行
- LLM 驱动的页面结构化 JSON 抽取与摘要
- 多线程/多进程批量处理，支持代理与缓存策略

## 适用场景

- 为 RAG 流水线准备 LLM 可读的网页语料
- 批量抓取 Google 等搜索结果页做结构化分析
- 抓取需要 JS 渲染或代理的站点内容
- 对已知 URL 列表做异步批量抓取并轮询结果

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: AnyCrawl is a high‑performance crawling and scraping toolkit:
> L38: - **AI extraction**: LLM‑powered structured data (JSON) extraction from pages
> L40: LLM‑friendly. Easy to integrate and use.

## 星数曲线

```mermaid
xychart-beta
    title "any4ai/AnyCrawl 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3564 --> 3649
    line [3571, 3578, 3582, 3583, 3588, 3599, 3602, 3603, 3604, 3608, 3609, 3615, 3617, 3619, 3624, 3625, 3631, 3634, 3631, 3632, 3633, 3638, 3639, 3640, 3642]
```

2026-11-20 3,571 → 2026-12-19 3,642（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5e46702756cb` · [字段定义](../../DATASET.md)*
