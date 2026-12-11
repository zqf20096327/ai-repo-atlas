# any4ai/AnyCrawl

⭐ 3,631 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/any4ai/AnyCrawl) · [官网](https://anycrawl.dev) · 组织维护

**把网站抓取为 LLM 就绪数据的 Node.js 爬虫工具**

Node.js/TypeScript 编写的抓取工具包，提供四类接口：单页抓取（/v1/scrape）、全站爬取（/v1/crawl）、批量抓取（/v1/batch/scrape）与搜索结果抓取（/v1/search），支持 cheerio/playwright/puppeteer 多种引擎并经 CloakBrowser 运行浏览器实例，具备多线程/多进程与任务队列（Redis）。可自托管并开启 API key 认证，也提供托管 API；LLM 抽取功能经 OpenAI 兼容接口调用模型，从页面生成结构化 JSON。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类 API：单页抓取、全站爬取、批量抓取、SERP 搜索结果
- cheerio/playwright/puppeteer 三种引擎，浏览器经 CloakBrowser 运行并带指纹管理
- LLM 抽取：经 OpenAI 兼容接口将页面内容转为结构化 JSON
- 自托管支持 Docker Compose、API key 认证与缓存/S3 存储配置

## 适用场景

- 为 RAG 检索库批量抓取网页并转为 LLM 可用格式
- 批量获取搜索引擎结果页的结构化数据
- 对已知 URL 列表做异步批量抓取并轮询取回结果
- 自托管爬虫服务并配置代理与认证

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
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3518 --> 3641
    line [3528, 3532, 3537, 3547, 3553, 3560, 3566, 3571, 3578, 3582, 3583, 3588, 3599, 3602, 3603, 3604, 3608, 3609, 3615, 3617, 3619, 3624, 3625, 3631, 3631]
```

2026-11-12 3,528 → 2026-12-11 3,631（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a6bc5f05d9fd` · [字段定义](../../DATASET.md)*
