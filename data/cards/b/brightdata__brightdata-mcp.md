# brightdata/brightdata-mcp

⭐ 2,805 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI agent 提供实时网页搜索、抓取与浏览器自动化的 MCP 服务器**

Bright Data 提供的 MCP 服务器，向 AI agent 与 MCP 兼容客户端开放 33 个工具，覆盖网页搜索（Bing/Google 结果结构化）、任意 URL 转 Markdown/JSON、1,200+ 预建抓取器的结构化数据、远程浏览器自动化（15 个工具）及 ChatGPT 应答采集。部署方式为托管远程服务器（一个 URL）或本地 npx 运行。依赖 Bright Data 账号的 API token，含每月 5,000 次免费请求额度，超出按量计费；抓取工具不渲染 JavaScript，需交互的页面走浏览器工具。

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

- 33 个工具：搜索、抓取、预建抓取器、浏览器自动化、数据集查询
- 1,200+ 预建抓取器覆盖 Amazon、LinkedIn、TikTok、npm、PyPI 等平台
- 托管远程服务器与本地 npx 两种部署方式
- 按 groups/tools 参数裁剪加载的工具以减少上下文占用

## 适用场景

- 让 agent 用实时网络数据回答问题而非依赖训练数据
- 电商比价与产品数据结构化采集
- 为编码 agent 按需获取 npm/PyPI/GitHub 包信息
- 社交媒体平台的资料与帖子监控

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
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16"]
    y-axis "stars" 2721 --> 2812
    line [2728, 2730, 2733, 2732, 2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800, 2801, 2802, 2803, 2805, 2805]
```

2026-11-17 2,728 → 2026-12-16 2,805（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `43ae03be721e` · [字段定义](../../DATASET.md)*
