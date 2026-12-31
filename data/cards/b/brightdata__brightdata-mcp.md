# brightdata/brightdata-mcp

⭐ 2,822 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI 代理与 LLM 提供网页搜索、抓取、结构化数据与浏览器自动化的 MCP 服务器**

Bright Data MCP 服务器通过 Model Context Protocol 向 AI 代理、编码代理、聊天助手等 MCP 兼容客户端提供 33 个工具，覆盖网页搜索（Bing/Google）、页面抓取（Markdown/文本/HTML/JSON-LD）、数千个预建爬虫的结构化 JSON 数据、远程浏览器自动化及 ChatGPT 响应采集。提供托管远程服务器（一个 URL 即用）与本地 npx 实例两种部署方式。免费层每月 5,000 次请求，超出后按量计费；爬虫按返回记录计费，页面超 40,000 字符需分页读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 个工具覆盖搜索、抓取、结构化数据与浏览器自动化
- 托管远程服务器与本地 npx 实例两种部署方式
- 数千个预建爬虫返回干净 JSON，支持 Amazon、LinkedIn、TikTok、npm、PyPI 等
- 免费层每月 5,000 次请求，无需信用卡

## 适用场景

- 让 AI 代理用实时网络数据回答问题而非仅靠训练数据
- 以结构化 JSON 读取电商产品价格、库存与评论数据
- 为代理替换内置 fetch 与搜索工具，处理需 JavaScript 的页面
- 批量采集社交媒体平台的内容与互动数据

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **33 tools** covering:
> L36: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2733 --> 2830
    line [2741, 2770, 2800, 2801, 2802, 2803, 2805, 2806, 2808, 2811, 2813, 2814, 2815, 2816, 2818, 2822, 2822]
```

2026-12-02 2,741 → 2026-12-31 2,822（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7641407562bb` · [字段定义](../../DATASET.md)*
