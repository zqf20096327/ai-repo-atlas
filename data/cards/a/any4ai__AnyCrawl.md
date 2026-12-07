# any4ai/AnyCrawl

⭐ 3,625 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/any4ai/AnyCrawl) · [官网](https://anycrawl.dev) · 组织维护

**把网站转成 LLM 就绪数据的 Node.js 爬虫与 SERP 提取工具**

Node.js/TypeScript 编写的爬取与抓取工具包，提供四类能力：SERP 抓取、单页内容提取、整站遍历、批量抓取任务，并支持用 LLM 从页面提取结构化 JSON 数据。通过 HTTP API 调用，可自托管，支持 Docker Compose 与单容器运行，需 Redis 作为组件。抓取引擎可选 cheerio（静态解析）、playwright、puppeteer（JS 渲染），自托管浏览器引擎默认经 CloakBrowser 启动，需 Node.js 20+；支持 HTTP/SOCKS 代理与缓存控制。MIT 许可。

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

- 单页抓取、整站爬取、批量抓取、SERP 结果提取四类任务
- LLM 驱动的页面结构化 JSON 提取，支持 OpenAI 兼容 provider 配置
- cheerio/playwright/puppeteer 多引擎，多线程/多进程批处理
- Docker Compose 与单容器自托管，内置 API key 认证机制

## 适用场景

- 为 RAG 或 LLM 训练准备网页语料数据
- 批量抓取搜索引擎结果页做结构化提取
- 整站遍历采集并转成 Markdown 等友好格式
- 通过代理与浏览器引擎抓取 JS 渲染页面

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: AnyCrawl is a high‑performance crawling and scraping toolkit:
> L38: - **AI extraction**: LLM‑powered structured data (JSON) extraction from pages
> L244: We build simple, reliable, and scalable tools for the AI ecosystem.

## 星数曲线

```mermaid
xychart-beta
    title "any4ai/AnyCrawl 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3469 --> 3639
    line [3483, 3523, 3528, 3532, 3537, 3547, 3553, 3560, 3566, 3571, 3578, 3582, 3583, 3588, 3599, 3602, 3603, 3604, 3608, 3609, 3615, 3617, 3619, 3624, 3625]
```

2026-11-07 3,483 → 2026-12-07 3,625（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f22760cb2e2d` · [字段定义](../../DATASET.md)*
