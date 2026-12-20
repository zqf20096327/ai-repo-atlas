# D4Vinci/Scrapling

⭐ 109,947 · Python · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护 · 中文 README

**供开发者的 Python 网页抓取框架，含浏览器渲染、爬虫与 MCP 接入**

Scrapling 是一个将 HTTP 请求、隐身浏览器、解析提取与并发爬取整合到单一库的 Python 网页抓取框架。支持静态页面抓取、JavaScript 渲染、Cloudflare 挑战处理、代理轮换、会话持久化、暂停/恢复爬取与 JSON/JSONL/CSV/XML 导出；提供 Scrapy 风格的 Spider API、AutoThrottle 限速与 robots.txt 合规选项。可通过 Python、终端 CLI 使用，也可通过 MCP 服务器和 Agent Skill 供 AI agent 调用并输出 Markdown。提供 sponsors 代理服务广告，抓取目标站点需自担合规责任。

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

- Fetcher/StealthyFetcher 两类抓取器，支持 TLS 指纹伪装与 Playwright/Chromium 渲染
- Scrapy 风格 Spider API，含并发爬取、AutoThrottle、暂停/恢复与流式输出
- 内置 MCP 服务器与 Agent Skill，可从 AI agent 调用并输出干净 Markdown
- 智能元素追踪：页面变更后按相似度算法重新定位元素

## 适用场景

- 抓取静态页面或渲染 JavaScript 的动态网站并提取结构化数据
- 对整个网站进行并发爬取并导出 JSON/CSV 等格式
- 让 AI agent 通过 MCP 服务器浏览网页并提取数据
- 采集公开 Shopify 商店的商品列表

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L60: Use it from Python, the terminal, or your AI agent through its MCP server and Agent Skill. From extracting a few fi
> L195: ### AI Features

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 104101 --> 110478
    line [104632, 104805, 104997, 105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814, 108005, 108165, 108285, 108448, 108748, 108968, 109098, 109207, 109332, 109478, 109585, 109747, 109843, 109947]
```

2026-11-21 104,632 → 2026-12-20 109,947（+5,315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3c7e55e620df` · [字段定义](../../DATASET.md)*
