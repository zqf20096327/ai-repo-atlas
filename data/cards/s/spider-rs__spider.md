# spider-rs/spider

⭐ 2,881 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/spider-rs/spider) · [官网](https://spider.cloud/github) · 组织维护

**给开发者的 Rust 并发爬虫/抓取库，可输出 Markdown 供模型使用**

Rust 编写的网站并发爬取与抓取库，以 crate、CLI、Node.js、Python 包和 MCP server 多种形态分发。默认走纯 HTTP 抓取，页面需要 JS 渲染时启用 headless Chrome（chrome/smart feature）；支持流式逐页交付、页数/深度/预算/并发等限制、cron 定时与磁盘/内存缓存、sitemap 发现、WARC 1.1 输出、代理列表与 decentralized 多机抓取。开源版 MIT 免费；Spider Cloud 提供代理、托管浏览器与抓取 API，按量付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP 优先、按需 headless Chrome 渲染的 smart 抓取模式
- subscribe() 流式逐页回调，输出可直接给模型或向量库的 Markdown
- 页数/深度/预算/延迟/robots.txt/正则黑白名单等可配置限制
- spider_worker 多机分布式抓取与 cron 定时、缓存、WARC 输出

## 适用场景

- 为 RAG 管道批量抓取站点并输出 Markdown
- 定时抓取与缓存站点内容做数据采集
- 通过 MCP server 让 coding agent 调用爬取工具
- 需要代理或托管浏览器的大规模抓取迁移到 Spider Cloud

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L95: ## For AI agents
> L97: Spider Cloud hosts an MCP server at `https://mcp.spider.cloud/mcp`. It signs in with OAuth on the first tool call. 
> L50: `Smart` mode sends each request through Spider's proxies. When that fetch fails, it hands the page to the scrape AP

## 星数曲线

```mermaid
xychart-beta
    title "spider-rs/spider 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2835 --> 2885
    line [2839, 2840, 2842, 2845, 2848, 2849, 2850, 2854, 2855, 2856, 2857, 2860, 2863, 2864, 2865, 2864, 2865, 2867, 2870, 2874, 2875, 2881, 2881]
```

2026-11-08 2,839 → 2026-12-08 2,881（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `aa8c7dc3341e` · [字段定义](../../DATASET.md)*
