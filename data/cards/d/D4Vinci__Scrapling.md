# D4Vinci/Scrapling

⭐ 107,814 · Python · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护 · 中文 README

**给开发者与 AI agent 用的 Python 网页抓取框架**

Python 网页抓取框架，将 HTTP 请求、隐身浏览器、解析提取与并发爬取整合到一个库中。核心机制包括 Scrapy 风格的 Spider API、并发爬取与 AutoThrottle 自动限速、crawldir 暂停/恢复、浏览器 TLS 指纹伪装、Cloudflare Turnstile 处理、代理轮换、CSS/XPath/正则选择、网站改版后的元素重定位，以及 JSON/JSONL/CSV/XML 导出。可通过 Python、CLI 交互式 shell 使用，也提供 MCP server 与 Agent Skill 供 AI agent 调用。PyPI 与 Docker 均有分发。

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

- Spider 爬虫框架：并发爬取、AutoThrottle 自适应限速、暂停/恢复、流式输出
- StealthyFetcher 支持 Playwright 浏览器自动化与 Cloudflare Turnstile/Interstitial 绕过
- 智能元素跟踪与相似元素定位，应对网页结构变化
- 提供 MCP server 与 Agent Skill，供 AI agent 调用抓取

## 适用场景

- 抓取静态页面、渲染 JavaScript 页面并提取结构化数据
- 搭建带代理轮换、重试与限速的大规模网站爬虫
- 让 AI agent 通过 MCP 抓取网页并输出为干净 Markdown

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L60: Use it from Python, the terminal, or your AI agent through its MCP server and Agent Skill. From extracting a few fi
> L203: ### AI Features

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 87603 --> 109651
    line [90781, 91673, 89440, 99738, 101059, 101589, 102072, 102469, 102854, 103274, 103631, 103931, 104184, 104397, 104632, 104805, 104997, 105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814]
```

2026-11-01 90,781 → 2026-12-04 107,814（+17,033）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1d7a5330df39` · [字段定义](../../DATASET.md)*
