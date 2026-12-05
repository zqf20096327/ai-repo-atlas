# oxylabs/oxylabs-mcp

⭐ 106 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/oxylabs/oxylabs-mcp) · [官网](https://oxylabs.io) · 组织维护

**给 AI 助手接入网页抓取能力的 MCP 服务器**

Oxylabs 官方的 MCP 服务器，在 AI 模型与网页数据之间架桥：提供 10 个工具，覆盖任意 URL 抓取、JavaScript 渲染、Google/Amazon 搜索与商品页解析、AI 驱动的抽取/爬取/浏览器代理/网页搜索/站点映射，输出 JSON/CSV/Markdown 等格式。支持托管实例（免安装）与本地运行（uvx 或源码），凭据经环境变量或 HTTP 头传递。使用需具备 Oxylabs Web Scraper API 账号或 AI Studio API key，提供 1 周试用与 1000 免费 credits。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 universal_scraper 等 10 个 MCP 工具，含 JS 渲染与 geo 定向
- AI Studio 工具支持 prompt 驱动的爬取、浏览器操作与站点映射
- 支持托管实例与本地运行（uvx/源码），及 streamable-HTTP 自托管
- HTML 自动转 Markdown、CAPTCHA 处理与 195+ 国家代理池

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端抓取并总结网页内容
- 以 prompt 驱动爬虫跨多页收集站点数据
- 提取 Google 搜索与 Amazon 商品页的结构化数据

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: The Oxylabs MCP server provides a bridge between AI models and the web. It enables them to scrape any URL, render J
> L31: It is built on the Model Context Protocol (MCP), the open standard for connecting AI assistants to external tools a

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/oxylabs-mcp 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-15", "2026-11-23", "2026-12-02", "2026-12-05"]
    y-axis "stars" 103 --> 107
    line [104, 105, 106, 105, 106, 106]
```

2026-11-01 104 → 2026-12-05 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e1a11c69ba59` · [字段定义](../../DATASET.md)*
