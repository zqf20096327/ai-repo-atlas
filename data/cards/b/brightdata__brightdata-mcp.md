# brightdata/brightdata-mcp

⭐ 2,805 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI agent 提供网页搜索/抓取/浏览器自动化的 MCP 服务器**

Bright Data 出品的 MCP 服务器，通过 33 个工具向 AI agent 与 LLM 客户端暴露公共网页数据能力：Bing/Google 结构化搜索、任意 URL 转 Markdown/HTML/JSON-LD、1,200+ 预建站点抓取器输出结构化 JSON、远程浏览器自动化（点击/输入/截图），以及向 ChatGPT 发送 prompt 收集回答。支持托管远程服务器（一个 URL，免安装）与本地 `npx @brightdata/mcp` 两种部署方式。每月 5,000 次免费请求，超出后按量付费，可在控制台设置消费上限。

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

- 33 个 MCP 工具，覆盖搜索、抓取、结构化数据与远程浏览器自动化
- 1,200+ 预建抓取器（Amazon、LinkedIn、TikTok、npm、PyPI 等）输出 JSON
- 托管远程与本地 npx 两种部署方式，支持 Claude Desktop/Code、Cursor、VS Code 等 MCP 客户端
- 通过 GROUPS/TOOLS 参数按需加载工具子集以减少 agent 上下文占用

## 适用场景

- 让 AI agent 用实时网页数据回答问题，替代内置的 fetch/search 工具
- 以结构化 JSON 读取电商产品价格、库存、评论数据
- 抓取 npm/PyPI/GitHub 包信息供编码 agent 使用
- 监测 LinkedIn/Instagram/TikTok 等平台的社媒内容与互动指标

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **33 tools** covering:
> L36: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2716 --> 2813
    line [2724, 2726, 2727, 2729, 2728, 2730, 2733, 2732, 2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800, 2801, 2802, 2803, 2805, 2805]
```

2026-11-12 2,724 → 2026-12-11 2,805（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ed56c3543dcf` · [字段定义](../../DATASET.md)*
