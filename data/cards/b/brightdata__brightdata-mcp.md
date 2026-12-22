# brightdata/brightdata-mcp

⭐ 2,811 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI 代理提供网络搜索、抓取与浏览器自动化的 MCP 服务器**

Bright Data 的 MCP 服务器，向 AI 代理和 LLM 客户端开放 33 个工具：Bing/Google 结构化搜索、任意 URL 转 Markdown/JSON、1,200+ 预构建爬虫的结构化数据提取、远程浏览器自动化、企业/人物检索，以及向 ChatGPT 发送 prompt 收集回答。支持托管远程服务器（一个 URL 即用）与本地 npx 实例两种部署方式。免费层每月 5,000 次请求，超出后按量付费；页面超过 40,000 字符需分页读取，抓取工具不渲染 JavaScript。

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

- 33 个 MCP 工具覆盖搜索、抓取、结构化数据与浏览器自动化
- 1,200+ 预构建爬虫（Amazon、LinkedIn、TikTok、npm、PyPI 等）返回结构化 JSON
- 托管远程服务器（URL 接入）与本地 `npx @brightdata/mcp` 两种部署
- 远程浏览器工具处理需 JavaScript 或交互的页面

## 适用场景

- 让 AI 代理用实时网络数据回答问题而非训练数据
- 以结构化 JSON 读取电商产品价格、库存与评论
- 为编码代理按需获取 npm/PyPI 包与 GitHub 仓库信息
- 监控社交平台上的账号、帖子与互动数据

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **33 tools** covering:
> L36: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2726 --> 2818
    line [2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800, 2801, 2802, 2803, 2805, 2806, 2808, 2811, 2811]
```

2026-11-23 2,733 → 2026-12-22 2,811（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7b019658994e` · [字段定义](../../DATASET.md)*
