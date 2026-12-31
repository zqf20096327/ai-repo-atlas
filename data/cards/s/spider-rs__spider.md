# spider-rs/spider

⭐ 2,912 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/spider-rs/spider) · [官网](https://spider.cloud/github) · 组织维护

**用 Rust/Python/Node.js 抓取整站网页并输出 markdown 的爬虫**

Spider 提供开源爬虫与 Spider Cloud 托管两种形态，API 一致且可互换：给定 URL 后并发抓取链接，逐页流式返回内容，可输出 markdown。本地模式默认 HTTP 抓取，对需要 JavaScript 的页面调用 headless Chrome 渲染；支持页数/深度/预算限制、robots.txt、正则 allow/deny 列表、cron 定时、磁盘或内存缓存、WARC 1.1 输出、多机 spider_worker 分发、代理与远程 Chrome。开源版 MIT 许可，无需 API key；云版按站点计费（$40/月起）。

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

- smart 模式：HTTP 优先抓取，仅对 JS 页面启动 Chrome
- 流式输出（subscribe）与 cron 定时、HTTP 缓存、WARC 1.1
- decentralized 特性可将抓取分发到 spider_worker 多机进程
- 提供 CLI（spider_cli）与 MCP 服务器（spider_mcp）

## 适用场景

- 整站抓取并转换为 markdown 供后续处理
- 为 AI agent 提供 MCP 网页抓取工具
- 对需要登录态或 JS 渲染的站点做截图与拦截抓取
- 多机分布式爬取大规模站点

## 场景标签

`网页抓取` `浏览器自动化` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L19: Give Spider a URL and it crawls the site, handing you each page as it lands. It comes in two forms with the same AP
> L22: - **Open source Spider** is the MIT licensed crawler you install. It runs on your machine, free and without an API 
> L126: Spider Cloud hosts an MCP server at `https://mcp.spider.cloud/mcp`. It signs in with OAuth on the first tool call.

## 星数曲线

```mermaid
xychart-beta
    title "spider-rs/spider 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2861 --> 2916
    line [2865, 2867, 2870, 2874, 2875, 2881, 2885, 2888, 2891, 2896, 2897, 2899, 2901, 2903, 2905, 2907, 2912]
```

2026-12-01 2,865 → 2026-12-31 2,912（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `939444557157` · [字段定义](../../DATASET.md)*
