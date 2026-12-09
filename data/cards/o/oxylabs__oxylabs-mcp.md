# oxylabs/oxylabs-mcp

⭐ 106 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/oxylabs/oxylabs-mcp) · [官网](https://oxylabs.io) · 组织维护

**给 MCP 客户端提供网页抓取与结构化数据提取的服务器**

Oxylabs 官方维护的 MCP 服务器，在 AI 模型与网页之间提供桥接：支持抓取任意 URL、JavaScript 渲染、HTML 转 Markdown、CAPTCHA 处理，并通过覆盖 195+ 国家的代理池访问地理受限内容。提供两组共 10 个工具（Web Scraper API 与 AI Studio 系列，含 AI 驱动抽取、爬取、浏览器代理与网站映射）。可通过官方托管实例免安装使用，或经 uvx/本地克隆在本地运行；需要 Oxylabs 账号凭据（API token 或 AI Studio API key）方可调用工具。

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

- 提供 universal_scraper、google/amazon 抓取等 Web Scraper API 工具与 ai_scraper、ai_crawler、ai_browser_agent 等 AI Studio 工具
- 支持托管实例（mcp.oxylabs.io）与本地运行（uvx 或 streamable-HTTP 自托管）两种接入方式
- 自动 HTML→Markdown 转换与无头浏览器 JavaScript 渲染，输出可嵌入向量库或提示词
- 凭据按需配置，未配置所需凭据的工具调用返回错误提示

## 适用场景

- 在 AI 助手内直接读取任意网页内容
- 将 Google/Amazon 结果以结构化 JSON 拉取给模型使用
- 把清洗后的 Markdown 文本喂入提示词或向量数据库
- 访问有地理限制或反爬机制的页面

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: The Oxylabs MCP server provides a bridge between AI models and the web. It enables them to scrape any URL, render J
> L35: It is built on the Model Context Protocol (MCP), the open standard for connecting AI assistants to external tools a

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/oxylabs-mcp 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-15", "2026-11-23", "2026-12-02", "2026-12-09"]
    y-axis "stars" 104 --> 107
    line [105, 106, 105, 106, 106]
```

2026-11-10 105 → 2026-12-09 106（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `18dfdf9a58e1` · [字段定义](../../DATASET.md)*
