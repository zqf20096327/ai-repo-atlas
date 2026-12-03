# any4ai/AnyCrawl

⭐ 3,615 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/any4ai/AnyCrawl) · [官网](https://anycrawl.dev) · 组织维护

**面向 LLM 的 Node.js 网页爬虫：抓取页面并生成 SERP 结果**

Node.js/TypeScript 编写的爬虫与抓取工具包，提供单页抓取、全站爬取、批量抓取与搜索引擎结果页（SERP）提取四类接口，输出 LLM-ready 数据；支持 cheerio/playwright/puppeteer 多引擎、多线程/多进程、代理配置与缓存，并提供基于 LLM 的页面结构化 JSON 提取功能。可通过托管 API 或 Docker 自托管方式使用，自托管支持 API Key 鉴权。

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

- 单页抓取/全站爬取/批量抓取/SERP 提取四类 API
- 支持 cheerio、playwright、puppeteer 三种抓取引擎
- LLM 驱动的页面结构化 JSON 提取，支持 OpenAI 兼容 provider
- 多线程/多进程批量任务，Docker Compose 自托管与 API Key 鉴权

## 适用场景

- 为 RAG 应用准备 LLM-ready 的网页语料
- 批量采集搜索引擎结果页数据
- 整站遍历并提取结构化内容
- 对已知 URL 列表执行异步批量抓取任务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: AnyCrawl is a high‑performance crawling and scraping toolkit:
> L38: - **AI extraction**: LLM‑powered structured data (JSON) extraction from pages
> L40: LLM‑friendly. Easy to integrate and use.

## 星数曲线

```mermaid
xychart-beta
    title "any4ai/AnyCrawl 星数(近 23 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 3470 --> 3628
    line [3485, 3487, 3483, 3523, 3528, 3532, 3537, 3547, 3553, 3560, 3566, 3571, 3578, 3582, 3583, 3588, 3599, 3602, 3603, 3604, 3608, 3609, 3615]
```

2026-10-31 3,485 → 2026-12-03 3,615（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d85f1abf022e` · [字段定义](../../DATASET.md)*
