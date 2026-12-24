# D4Vinci/Scrapling

⭐ 110,475 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**面向开发者的 Python 网页抓取框架，提供 MCP 接入**

Python 网页抓取框架，将快速 HTTP 请求、隐身浏览器、解析与并发爬取整合到一个库中。功能覆盖静态抓取、JavaScript 渲染、Cloudflare 挑战处理、持久会话、代理轮换、自动重试、暂停/恢复、断点续爬与 JSON/JSONL/CSV/XML 导出；提供类 Scrapy 的 Spider API、多种爬虫模板与自适应元素追踪。可通过 Python、CLI 或 MCP server/Agent Skill 使用，MCP 服务器允许 Claude、Cursor 等 AI agent 调用其抓取与浏览器能力。以 PyPI 包与 Docker 镜像分发。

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

- 类 Scrapy 的 Spider API 与并发爬取、AutoThrottle、暂停/恢复
- StealthyFetcher 支持 Playwright 浏览器自动化与 Cloudflare Turnstile/Interstitial 处理
- MCP Server 让 Claude/Cursor 等 AI agent 调用抓取、浏览器操作与截图
- 提供可直接安装的 Agent Skill 使编码 agent 掌握当前 API

## 适用场景

- 抓取静态页面、渲染 JavaScript 或捕获页面背后的 API 数据
- 用可复用会话与代理轮换构建整站爬虫
- 让 AI agent 通过 MCP 服务器浏览网页并提取数据
- 把抓取结果导出为 JSON/JSONL/CSV/XML 供下游使用

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L190: - 🤖 **MCP Server**: Let AI chatbots and agents (Claude/Cursor/etc) scrape through Scrapling with HTTP requests, br

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 104784 --> 110883
    line [105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814, 108005, 108165, 108285, 108448, 108748, 108968, 109098, 109207, 109332, 109478, 109585, 109747, 109843, 109947, 110055, 110181, 110260, 110375]
```

2026-11-25 105,292 → 2026-12-24 110,375（+5,083）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bb29ed82b818` · [字段定义](../../DATASET.md)*
