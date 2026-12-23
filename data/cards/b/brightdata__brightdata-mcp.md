# brightdata/brightdata-mcp

⭐ 2,813 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**MCP 服务器：为 AI agent 与 LLM 提供网页访问能力**

Bright Data 的 MCP 服务器，向 AI agent、编码代理与聊天助手暴露 33 个工具，覆盖网页搜索（Bing/Google 结构化结果）、任意 URL 转为 Markdown/text/HTML/JSON-LD 抓取、1,200+ 预建爬虫的结构化 JSON 提取、企业与人员检索、数据集市场、远程浏览器自动化，以及向 ChatGPT 发送 prompt 取回答案文本。部署方式为托管远程服务器（一个 URL）或本地 npx 实例；免费额度每月 5,000 次请求，超出按量计费，适配 Claude Desktop、Claude Code、Cursor、VS Code、Windsurf、Gemini CLI、Zed、Warp 等 MCP 客户端。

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

- 33 个 MCP 工具：搜索、抓取、结构化提取、浏览器自动化、LLM 响应采集
- 1,200+ 预建爬虫（Amazon/LinkedIn/Instagram/TikTok 等）返回结构化 JSON
- 托管远程与本地 npx 两种部署方式
- 支持 8+ MCP 客户端的配置说明与每月 5,000 次免费请求

## 适用场景

- 让 AI agent 用实时网页数据回答问题而非依赖训练数据
- 为电商分析读取价格、库存、评论等结构化商品数据
- 给编码 agent 查询 npm/PyPI 包元数据与 GitHub 仓库文件
- 监测社交平台上的账号、帖子与互动数据

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **33 tools** covering:
> L36: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 2725 --> 2821
    line [2733, 2734, 2738, 2739, 2740, 2741, 2770, 2800, 2801, 2802, 2803, 2805, 2806, 2808, 2811, 2813]
```

2026-11-24 2,733 → 2026-12-23 2,813（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `4e5f0e312dfb` · [字段定义](../../DATASET.md)*
