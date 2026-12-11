# D4Vinci/Scrapling

⭐ 108,748 · Python · BSD-3-Clause · 推送 2026-12-08 · [GitHub](https://github.com/D4Vinci/Scrapling) · [官网](https://scrapling.readthedocs.io/en/latest/) · 个人维护

**Python 网页抓取框架，覆盖请求、解析、爬取与 AI 代理接入**

Scrapling 是一个 Python 网页抓取框架，将 HTTP 请求、隐身浏览器、解析与并发爬取整合在一个库中。功能包括 JavaScript 渲染、反爬处理（Cloudflare Turnstile 等）、持久会话、代理轮换、自动重试、暂停/恢复，以及 Spider 式爬虫 API 与 JSON/JSONL/CSV/XML 导出。提供 CLI、交互式 shell，并通过 MCP 服务器与 Agent Skill 供 AI 代理调用。安装方式包括 PyPI 与 Docker。README 声明其反爬绕过能力（如指纹伪装、TLS 伪装）。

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

- MCP 服务器与 Agent Skill 供 AI 代理浏览和提取数据
- Spider 框架支持并发爬取、AutoThrottle、暂停/恢复与流式输出
- 隐身浏览器支持 Playwright Chromium/Chrome 与指纹伪装
- 解析支持自适应元素跟踪与相似元素匹配，输出干净 Markdown

## 适用场景

- 抓取静态页面或需 JavaScript 渲染的动态页面
- 构建带代理轮换与限速的整站爬虫
- 让 AI 代理通过 MCP 服务器抓取并提取网页数据
- 提取网站后台 API 数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Scrapling is a Python Web Scraping framework that brings fast HTTP requests, stealth browsers, powerful parsing, an
> L60: Use it from Python, the terminal, or your AI agent through its MCP server and Agent Skill. From extracting a few fi
> L67: - **Scrape with AI or from your terminal**: An MCP server for AI agents to browse and extract data, an Agent Skill,

## 星数曲线

```mermaid
xychart-beta
    title "D4Vinci/Scrapling 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 101405 --> 109415
    line [102072, 102469, 102854, 103274, 103631, 103931, 104184, 104397, 104632, 104805, 104997, 105292, 105771, 105985, 106359, 106784, 107048, 107301, 107590, 107814, 108005, 108165, 108285, 108448, 108748, 108748]
```

2026-11-12 102,072 → 2026-12-11 108,748（+6,676）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `139df874325a` · [字段定义](../../DATASET.md)*
