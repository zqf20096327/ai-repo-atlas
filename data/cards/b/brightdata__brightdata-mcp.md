# brightdata/brightdata-mcp

⭐ 2,811 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI agent 和 LLM 提供网页搜索、抓取与浏览器自动化的 MCP 服务器**

Bright Data 提供的 MCP 服务器，向 AI agent、coding agent 与聊天助手暴露 33 个工具，覆盖网页搜索（Bing/Google 结果结构化输出）、任意 URL 转 Markdown/HTML/JSON-LD 抓取、1,200+ 预置爬虫的结构化数据抽取（Amazon、LinkedIn、TikTok 等）、远程浏览器自动化以及向 ChatGPT 发送 prompt 收集回答。提供托管远程服务器（URL 即用）与本地 `npx @brightdata/mcp` 两种部署方式。免费层每月 5,000 次请求，超出按量计费；工具可按分组加载以减少 agent 上下文占用。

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

- 33 个工具覆盖搜索、抓取、结构化抽取与浏览器自动化
- 托管远程服务器与本地 npx 两种部署方式
- 1,200+ 预置爬虫返回 JSON，无需解析 HTML
- GROUPS/TOOLS 参数按需加载工具以减少上下文

## 适用场景

- 让 agent 用实时网页数据回答问题而非依赖训练数据
- 以结构化 JSON 读取电商产品价格与评论数据
- 替换 agent 内置的 fetch/search 工具，处理需要 JavaScript 的页面
- 采集 npm/PyPI/GitHub 包与仓库元数据辅助编码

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
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2725 --> 2818
    line [2732, 2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800, 2801, 2802, 2803, 2805, 2806, 2808, 2811, 2811]
```

2026-11-21 2,732 → 2026-12-20 2,811（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `673adac3fbff` · [字段定义](../../DATASET.md)*
