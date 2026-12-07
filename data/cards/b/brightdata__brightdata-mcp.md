# brightdata/brightdata-mcp

⭐ 2,802 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI agent 提供实时网页访问的 MCP 服务器（34 个工具）**

Bright Data 官方的 Model Context Protocol 服务器，向 MCP 兼容客户端开放 34 个工具：Bing/Google 结构化搜索、任意 URL 转 Markdown/HTML/JSON-LD 抓取、1,200+ 预建爬虫的结构化 JSON 数据（Amazon、LinkedIn、TikTok 等）、远程浏览器自动化，以及采集 ChatGPT 回答文本。支持托管远程服务器（一个 URL，免安装）与本地 `npx @brightdata/mcp` 两种部署；按月 5,000 次免费请求，超出按量计费；可用 groups/tools 参数控制加载的工具组。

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

- 34 个工具：搜索、抓取、结构化数据、浏览器自动化
- 1,200+ 预建爬虫免解析 HTML 直接返回 JSON
- 托管远程服务器（URL 接入）与本地 npx 部署两种方式
- groups/tools 参数按需加载工具组以减少上下文占用

## 适用场景

- 让 AI agent 用实时网页数据回答问题而非训练数据
- 以结构化 JSON 读取电商产品价格、评分、库存
- 为编程 agent 按需获取 npm/PyPI/GitHub 包与仓库数据
- 监控 LinkedIn/Instagram/TikTok 等平台的结构化内容

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **34 tools** covering:
> L36: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2675 --> 2813
    line [2686, 2715, 2718, 2722, 2724, 2726, 2727, 2729, 2728, 2730, 2733, 2732, 2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800, 2801, 2802, 2802]
```

2026-11-07 2,686 → 2026-12-07 2,802（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a83afd66c106` · [字段定义](../../DATASET.md)*
