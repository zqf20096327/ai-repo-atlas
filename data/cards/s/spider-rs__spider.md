# spider-rs/spider

⭐ 2,905 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/spider-rs/spider) · [官网](https://spider.cloud/github) · 组织维护

**Rust 并发网页爬虫与抓取库，为 AI 输出 markdown 页面**

以 Rust crate 为核心的网页爬取与抓取工具：默认走 HTTP 并发抓取，需要 JS 渲染时通过 chrome feature 调用 headless Chrome；支持流式订阅每页落地、页数/深度/预算/robots.txt/正则黑白名单等限制、cron 定时与磁盘/内存缓存、sitemap 发现与 WARC 1.1 输出。可通过 decentralized feature 拆到 spider_worker 多机抓取；Spider Cloud 提供代理与托管浏览器（付费）。提供 CLI、Node.js/Python 绑定与 MCP server。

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

- HTTP 优先、smart feature 按需启用 Chrome 渲染
- subscribe() 流式交付每个页面
- 多机抓取：decentralized feature 与 spider_worker 进程
- 四种安装形态：crate、CLI、npm、pip，另有 spider_mcp

## 适用场景

- 整站抓取并把页面转成 markdown 喂给模型或向量库
- 定时爬取站点并缓存到本地
- 需要 JS 渲染的页面用 headless Chrome 抓取
- 给 coding agent 提供 MCP 抓取工具

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A web crawler and scraper for Rust.
> L52: `Smart` mode sends each request through Spider's proxies. When that fetch fails, it hands the page to the scrape AP
> L99: Spider Cloud hosts an MCP server at `https://mcp.spider.cloud/mcp`. It signs in with OAuth on the first tool call. 

## 星数曲线

```mermaid
xychart-beta
    title "spider-rs/spider 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2860 --> 2909
    line [2864, 2865, 2864, 2865, 2867, 2870, 2874, 2875, 2881, 2885, 2888, 2891, 2896, 2897, 2899, 2901, 2903, 2905, 2905]
```

2026-11-27 2,864 → 2026-12-26 2,905（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `780b309fc18f` · [字段定义](../../DATASET.md)*
