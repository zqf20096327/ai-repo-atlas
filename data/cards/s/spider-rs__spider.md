# spider-rs/spider

⭐ 2,897 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/spider-rs/spider) · [官网](https://spider.cloud/github) · 组织维护

**Rust 并发网页爬取与抓取库，产出可直接入模型的页面数据**

以 Rust 库形式提供的并发网站爬取与抓取引擎：并发发现链接、抓取页面并流式交付，支持纯 HTTP 与 headless Chrome 渲染（`chrome`/`smart` feature 按需开启）。提供页数/深度/预算/并发/robots.txt/正则黑白名单等限制配置，支持 cron 调度、磁盘或内存缓存、sitemap 发现与 WARC 1.1 输出，`decentralized` feature 可将抓取分发到多台 spider_worker 主机。可通过 feature flag 切换到 Spider Cloud 托管的代理与浏览器集群。提供 Rust/CLI/Node.js/Python 多端安装与 MCP server。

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

- 并发爬取与流式交付，README 记录 Apple M1 Max 上回环爬取 100,000 页用 3.9 秒
- smart 模式按页判断：HTTP 优先，仅 JS 渲染页面才开 Chrome
- 提供 MCP server（本地 spider_mcp crate 与 mcp.spider.cloud 托管端点）
- 多机部署：decentralized feature 将抓取移至 spider_worker 进程

## 适用场景

- 为 RAG 或向量库批量抓取整站页面并转成 markdown
- 定时与缓存化的站点内容监控采集
- 需要 JS 渲染、代理或截图/请求拦截的抓取任务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A web crawler and scraper for Rust.
> L78: - **HTTP first, Chrome when a page needs it.** With the `smart` feature, `crawl_smart()` fetches over plain HTTP an
> L97: Spider Cloud hosts an MCP server at `https://mcp.spider.cloud/mcp`. It signs in with OAuth on the first tool call. 

## 星数曲线

```mermaid
xychart-beta
    title "spider-rs/spider 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2852 --> 2901
    line [2856, 2857, 2860, 2863, 2864, 2865, 2864, 2865, 2867, 2870, 2874, 2875, 2881, 2885, 2888, 2891, 2896, 2897, 2897]
```

2026-11-22 2,856 → 2026-12-21 2,897（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9ad722b687d4` · [字段定义](../../DATASET.md)*
