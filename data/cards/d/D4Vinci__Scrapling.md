# D4Vinci/Scrapling

⭐ 110,260 · Python · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**给开发者的一体化 Python 网页抓取框架，支持 AI agent 经 MCP 调用**

Python 网页抓取框架，将 HTTP 请求、隐身浏览器、解析提取与并发爬取整合在单一库中。功能覆盖：Fetcher/StealthyFetcher 两种抓取方式（TLS 指纹伪装、JavaScript 渲染、Cloudflare 处理）、Scrapy 风格的 Spider 爬虫 API（并发控制、AutoThrottle、暂停恢复、robots.txt 合规、流式输出）、CSS/XPath/文本/正则选择与自适应元素追踪、JSON/JSONL/CSV/XML 导出。可通过 Python、终端 CLI 或 AI agent 的 MCP 服务器与 Agent Skill 使用。PyPI 与 Docker 分发。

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

- Scrapy 风格 Spider API 与内置 JSON/JSONL/CSV/XML 导出
- StealthyFetcher 支持 Playwright Chromium 与浏览器指纹伪装
- MCP 服务器与 Agent Skill 供 AI agent 调用抓取
- 自适应元素追踪与相似元素匹配解析

## 适用场景

- 采集静态页面或渲染 JavaScript 的动态网站数据
- 带代理轮换与限速自适应的大规模并发爬取
- 让 AI agent 通过 MCP 浏览网页并提取数据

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 104471 --> 110786
    line [104997, 105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814, 108005, 108165, 108285, 108448, 108748, 108968, 109098, 109207, 109332, 109478, 109585, 109747, 109843, 109947, 110055, 110181, 110260]
```

2026-11-24 104,997 → 2026-12-23 110,260（+5,263）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3637725cfad6` · [字段定义](../../DATASET.md)*
