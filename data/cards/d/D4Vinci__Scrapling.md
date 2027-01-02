# D4Vinci/Scrapling

⭐ 111,295 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**Python 网页抓取框架，供开发者完成抓取与爬取全流程**

将 HTTP 请求、隐身浏览器、解析提取与并发爬取整合进单一 Python 库：支持静态页面抓取、JavaScript 渲染、Cloudflare Turnstile/Interstitial 处理、持久会话、代理轮换、自动重试与暂停/恢复，提供类 Scrapy 的 Spider API、多种爬虫模板及 JSON/JSONL/CSV/XML 导出。可通过 Python、终端 CLI 或交互式 shell 使用；另提供 MCP Server 与 Agent Skill，使 AI agent 能调用其抓取能力，并可将页面转为 Markdown 供 RAG 使用。使用 Playwright 浏览器时需另行安装浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 24,41 位贡献者
- 涨星:近 1 天 **+276**(自 20261016 起算)
- 安装:pypi 包 `scrapling` 月下载 919,855
- 平台:— · 协议:MCP

## 能力要点

- Fetcher/StealthyFetcher 双通道抓取：TLS 指纹伪装、HTTP/3、浏览器指纹伪装与反爬绕过
- 类 Scrapy Spider API：并发爬取、AutoThrottle、暂停/恢复、流式输出、robots.txt 遵循选项
- MCP Server 与 Agent Skill 接入 AI agent，支持截图、登录态与后台 API 捕获
- page.markdown() 一行生成清洗后的 Markdown，ContentSpider 可将整站爬为语料

## 适用场景

- 抓取含 JavaScript 渲染或 Cloudflare 防护的网页数据
- 构建带并发限速与断点续爬的大规模站点爬虫
- 让 AI agent/Claude/Cursor 通过 MCP 调用抓取工具
- 将网页或整站转为 Markdown 语料供 RAG 使用

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L166: - 🤖 **MCP Server**: Let AI chatbots and agents (Claude/Cursor/etc) scrape through Scrapling with HTTP requests, br
> L167: - 🧠 **Agent Skill**: A ready-to-install Agent Skill that teaches coding agents the whole library, so the code they

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 107474 --> 111558
    line [107814, 108005, 108165, 108285, 108448, 108748, 108968, 109098, 109207, 109332, 109478, 109585, 109747, 109843, 109947, 110055, 110181, 110260, 110375, 110475, 110550, 110647, 110747, 110998, 111127, 111218, 111218]
```

2026-12-04 107,814 → 2027-01-02 111,218（+3,404）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `68c4538bbffe` · [字段定义](../../DATASET.md)*
