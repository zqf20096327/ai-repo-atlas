# D4Vinci/Scrapling

⭐ 108,448 · Python · BSD-3-Clause · 推送 2026-12-07 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**Python 网页抓取框架：请求、渲染、解析到爬取一体化**

将快速 HTTP 请求、隐身浏览器、解析与并发爬取整合于单个 Python 库：支持静态抓取、JavaScript 渲染、Cloudflare Turnstile 处理、持久会话、代理轮换、自动重试、暂停/恢复、流式输出，以及 JSON/JSONL/CSV/XML 导出。提供 Spider API（含 CrawlSpider、SitemapSpider 等模板）、CLI 与交互式 shell，并附带 MCP Server 与 Agent Skill 供 AI agent 调用。经 PyPI 与 Docker 分发，文档站为 scrapling.readthedocs.io。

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

- Spider API 支持并发爬取、AutoThrottle、暂停/恢复与流式模式
- StealthyFetcher 支持 Playwright Chromium、TLS 指纹伪装与 Cloudflare 绕过
- MCP Server 与 Agent Skill 使 AI agent 可直接调用抓取能力
- 自适应元素追踪：页面变更后重新定位元素

## 适用场景

- 从静态页面到整站爬取的数据采集
- 抓取需 JavaScript 渲染或有反爬防护的网站
- 通过 MCP 让 AI agent 浏览网页并提取数据
- 将网站内容导出为 Markdown 或结构化 JSON/CSV

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L60: Use it from Python, the terminal, or your AI agent through its MCP server and Agent Skill. From extracting a few fi
> L67: - **Scrape with AI or from your terminal**: An MCP server for AI agents to browse and extract data, an Agent Skill,

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 98884 --> 109139
    line [99738, 101059, 101589, 102072, 102469, 102854, 103274, 103631, 103931, 104184, 104397, 104632, 104805, 104997, 105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814, 108005, 108165, 108285, 108285]
```

2026-11-08 99,738 → 2026-12-08 108,285（+8,547）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fd44294fe92b` · [字段定义](../../DATASET.md)*
