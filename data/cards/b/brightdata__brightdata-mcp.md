# brightdata/brightdata-mcp

⭐ 2,800 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI agent 提供网页搜索、抓取与浏览器自动化的 MCP 服务器**

Bright Data MCP 服务器通过 Model Context Protocol 向 AI agent 提供 31 个工具：网页搜索（Bing/Google 结构化结果）、页面抓取为 Markdown/HTML/JSON、1,200+ 预构建爬虫的结构化数据、远程浏览器自动化（15 个工具）及 ChatGPT 响应采集。支持托管远程服务器（一个 URL）与本地 npx 运行两种部署方式，可按 GROUPS/TOOLS 参数裁剪加载的工具以控制上下文消耗。免费层每月 5,000 次请求，超出后按量计费；抓取工具不渲染 JavaScript，需交互的页面走浏览器工具。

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

- 31 个 MCP 工具覆盖搜索、抓取、结构化数据与浏览器自动化
- 1,200+ 预构建爬虫返回干净 JSON，覆盖 Amazon、LinkedIn、TikTok 等平台
- 托管 URL 免安装或本地 npx 部署，按 GROUPS/TOOLS 裁剪工具
- 长页面分片读取（snapshot_id 续读）与每批 5 个 URL 的并行采集

## 适用场景

- 让 AI agent 搜索并阅读实时网页数据回答问题
- 采集电商平台商品价格、评价与库存结构化数据
- 为编码 agent 按需获取 npm/PyPI 包元数据
- 监控社交平台账号帖子与互动指标

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **31 tools** covering:
> L35: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2675 --> 2811
    line [2698, 2703, 2686, 2715, 2718, 2722, 2724, 2726, 2727, 2729, 2728, 2730, 2733, 2732, 2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800]
```

2026-11-01 2,698 → 2026-12-04 2,800（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f8d3abfcdbce` · [字段定义](../../DATASET.md)*
