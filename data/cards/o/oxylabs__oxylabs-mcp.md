# oxylabs/oxylabs-mcp

⭐ 106 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/oxylabs/oxylabs-mcp) · [官网](https://oxylabs.io) · 组织维护

**让 AI 客户端抓取并结构化网页数据的 MCP 服务器**

Oxylabs 官方的 MCP 服务器，在 AI 模型与网页之间提供桥接：通过 10 个 MCP 工具抓取任意 URL、渲染 JavaScript 页面、将 HTML 清理为 Markdown、解析 Google/Amazon 结果、处理 CAPTCHA 并访问 195+ 国家的地理受限数据。工具分两组：Web Scraper API 工具（universal_scraper、google/amazon 抓取）与 AI Studio 工具（ai_scraper、ai_crawler、ai_browser_agent、ai_search、ai_map）。需 Oxylabs API 凭据，可用官方托管实例（免安装）或通过 uvx 本地运行，支持 Claude Desktop/Claude Code/Cursor 等客户端。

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

- 10 个 MCP 工具：通用抓取、搜索引擎/Amazon 解析、AI 抓取与爬取、浏览器 Agent
- 托管实例 mcp.oxylabs.io/mcp 免安装接入，也可 uvx 本地或 self-host HTTP 运行
- 无头浏览器 JS 渲染、HTML→Markdown 转换、CAPTCHA 管理与 195+ 国家代理池
- 凭据经环境变量或请求头传递，支持 streamable-HTTP 传输

## 适用场景

- 让 AI 助手抓取并总结指定网页内容
- 采集 Amazon 商品与搜索结果的结构化数据
- 基于提示词爬取多页网站数据并输出 JSON/CSV

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: The Oxylabs MCP server provides a bridge between AI models and the web. It enables them to scrape any URL, render J
> L33: It is built on the Model Context Protocol (MCP), the open standard for connecting AI assistants to external tools a
> L78: There are two ways to use the server: connect to the **hosted instance** (no installation)

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/oxylabs-mcp 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-15", "2026-11-23", "2026-12-02", "2026-12-08"]
    y-axis "stars" 103 --> 107
    line [104, 105, 106, 105, 106, 106]
```

2026-11-07 104 → 2026-12-08 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cd3abd0ffb5a` · [字段定义](../../DATASET.md)*
