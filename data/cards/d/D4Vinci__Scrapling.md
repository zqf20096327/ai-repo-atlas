# D4Vinci/Scrapling

⭐ 107,048 · Python · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**Python 网页抓取框架，覆盖请求、解析到并发爬取全流程**

将快速 HTTP 请求、隐身浏览器、解析提取与并发爬取整合到一个 Python 库中：支持静态抓取、JavaScript 渲染、Cloudflare Turnstile 处理、持久会话、代理轮换、自动重试与暂停/恢复爬取，内置 JSON/JSONL/CSV/XML 导出。提供 Spider 类爬虫 API（含 CrawlSpider/SitemapSpider 等模板）、CLI 命令与交互式 shell，并附带 MCP 服务器与 Agent Skill 供 AI agent 调用其抓取能力。通过 PyPI 与 Docker 分发。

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

- Spider API 支持并发爬取、AutoThrottle、暂停/恢复与流式输出
- StealthyFetcher 支持 Playwright 浏览器渲染与指纹伪装
- MCP 服务器与 Agent Skill 供 AI agent 调用抓取
- 内置 JSON/JSONL/CSV/XML 导出与 robots.txt 遵循选项

## 适用场景

- 抓取静态页面或需 JavaScript 渲染的动态网站
- 对整站进行带断点续爬的并发采集并导出结构化数据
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
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 87680 --> 108808
    line [90189, 90307, 90458, 90781, 91673, 89440, 99738, 101059, 101589, 102072, 102469, 102854, 103274, 103631, 103931, 104184, 104397, 104632, 104805, 104997, 105292, 105771, 105985, 106359, 106784, 107048, 107048]
```

2026-10-29 90,189 → 2026-12-01 107,048（+16,859）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `81c76ff64649` · [字段定义](../../DATASET.md)*
