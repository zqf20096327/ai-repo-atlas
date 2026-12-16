# D4Vinci/Scrapling

⭐ 109,478 · Python · BSD-3-Clause · 推送 2026-12-13 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**Python 网页抓取框架：提供请求、解析到爬取全流程，附带 MCP 供 AI agent 调用**

将 HTTP 请求、隐身浏览器（基于 Playwright）、解析提取与并发爬虫整合到单一 Python 库。抓取层支持 TLS 指纹伪装、Cloudflare 挑战处理、会话持久化、代理轮换、断点续爬、AutoThrottle 与 robots.txt 合规；解析层提供 CSS/XPath、相似元素匹配与自适应元素追踪。可从 Python、终端（CLI/交互 shell）或通过内置 MCP 服务器与 Agent Skill 供 AI agent 使用，支持 JSON/JSONL/CSV/XML 导出。PyPI 安装，另有 Docker 镜像。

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

- Scrapy 风格 Spider API：并发爬取、断点续爬、AutoThrottle、多种现成爬虫模板
- StealthyFetcher 支持 Playwright Chromium，可处理 Cloudflare Turnstile/Interstitial
- 自适应元素追踪与相似元素定位，输出干净 Markdown
- 内置 MCP 服务器与 Agent Skill，供 AI agent 浏览和提取数据

## 适用场景

- 抓取静态页面或渲染 JavaScript 的动态页面并提取字段
- 配置代理与并发策略对整站进行结构化爬取并导出 JSON/CSV
- 让 AI agent 通过 MCP 浏览网页并提取数据
- 抓取埋在页面背后的 API 响应数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L67: - **Scrape with AI or from your terminal**: An MCP server for AI agents to browse and extract data, an Agent Skill,
> L180: - **Dynamic Loading**: Fetch dynamic websites with full browser automation through the `StealthyFetcher` class sup

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 103047 --> 110062
    line [103631, 103931, 104184, 104397, 104632, 104805, 104997, 105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814, 108005, 108165, 108285, 108448, 108748, 108968, 109098, 109207, 109332, 109478]
```

2026-11-17 103,631 → 2026-12-16 109,478（+5,847）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `03e5cfdae0ff` · [字段定义](../../DATASET.md)*
