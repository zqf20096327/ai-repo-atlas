# spider-rs/spider

⭐ 2,914 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/spider-rs/spider) · [官网](https://spider.cloud/github) · 组织维护

**给开发者的多语言网站爬取抓取库：本地或云端抓整站**

一个以 Rust 实现核心、提供 Python/Node.js 绑定的网站爬取抓取库。同一套代码支持两种运行方式：本地运行（HTTP 优先抓取，需要 JavaScript 渲染时调用 headless Chrome）或通过 API key 交由 Spider Cloud 执行（自带代理出口、远端浏览器渲染，按量计费）。支持流式返回、页数/深度/预算限制、cron 调度、HTTP 缓存、WARC 输出、多机分布式抓取（spider_worker）、正则黑白名单等。附 CLI 与 MCP server 安装方式。本地爬虫为 MIT 许可，无需 API key。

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

- 同一代码库支持 Rust/Python/Node.js 三语言调用
- smart 模式：HTTP 优先，仅对 JS 页面启动 Chrome
- 流式返回每页内容，支持预算/深度/并发/robots.txt 限制
- 支持 spider_worker 多主机分布式抓取与 WARC 1.1 输出

## 适用场景

- 把整站页面抓成 markdown 文件用于后续处理
- 给 AI agent 提供网页抓取工具（MCP server）
- 定时抓取并缓存网站变更内容
- 从本机代理或云端代理出口抓取有反爬限制的站点

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Crawl any site from Rust, Python or Node.js, without running proxies or browsers.
> L137: |MCP server|`cargo install spider_mcp`|
> L142: - **HTTP first, Chrome when a page needs it.** With the `smart` feature, `crawl_smart()` fetches over plain HTTP a

## 星数曲线

```mermaid
xychart-beta
    title "spider-rs/spider 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2866 --> 2918
    line [2870, 2874, 2875, 2881, 2885, 2888, 2891, 2896, 2897, 2899, 2901, 2903, 2905, 2907, 2912, 2914, 2914]
```

2026-12-03 2,870 → 2027-01-02 2,914（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `335d40ac2a16` · [字段定义](../../DATASET.md)*
