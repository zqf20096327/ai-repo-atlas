# spider-rs/spider

⭐ 2,907 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/spider-rs/spider) · [官网](https://spider.cloud/github) · 组织维护

**面向开发者的 Rust 网页爬取与抓取库，输出 markdown**

以 Rust crate 为核心的网页爬取与抓取工具：给出 URL 即抓取整站页面并流式返回，输出 markdown 可直接供模型或向量库使用。支持纯 HTTP 抓取，带 chrome feature 时用无头 Chrome 渲染需要 JavaScript 的页面；提供页数/深度/延迟/并发/robots.txt/正则黑白名单等限制项、cron 定时与缓存、WARC 1.1 输出、spider_worker 分布式抓取、代理与截图等 Chrome 控制。本地模式免费、MIT 许可、无需 API key；另提供 Spider Cloud 托管服务与 CLI、Node.js、Python、MCP server 多端安装形式。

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

- HTTP 优先抓取，smart feature 下仅对需要 JS 的页面调用无头 Chrome
- 流式返回：subscribe() 每页落地即交付，输出 markdown
- 页数/深度/预算/并发/robots.txt/正则黑白名单等可配置限制
- 多机抓取：decentralized feature 将抓取移至 spider_worker 进程

## 适用场景

- 为 LLM 或向量库抓取整站内容并转为 markdown
- 批量抓取需要 JavaScript 渲染的站点页面
- 定时执行带缓存的站点爬取任务
- 通过 MCP server 让编码类 AI agent 调用爬取能力

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Crawl and scrape the web from Rust, on Spider Cloud or your own machine.
> L36: `Smart` mode sends each request through Spider's proxies. When that fetch fails, it hands the page to the scrape AP
> L79: - **HTTP first, Chrome when a page needs it.** With the `smart` feature, `crawl_smart()` fetches over plain HTTP an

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f57cf0003d83` · [字段定义](../../DATASET.md)*
