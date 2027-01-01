# brainfish-ai/webcrawl

⭐ 18 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/brainfish-ai/webcrawl) · [官网](https://webcrawl.app) · 组织维护

**给 AI agent 提供网页搜索/抓取/爬取的 API 与 MCP 服务器**

面向 AI agent 的网页访问工具集：提供搜索、抓取、站点映射、整站爬取、结构化抽取、解析、重排与页面监控等能力，通过一个 REST API、CLI 或一个 MCP 服务器交付。安装 `npx webcrawl setup` 即可把 MCP 服务器注册到 Claude Code、Cursor、Codex 等客户端并装入 agent 技能；也提供 Python/TypeScript/Rust SDK 连接托管服务。支持网页、PDF/Office、YouTube、GitHub、ArXiv、CVE、购物/机票/房产等目标类型的结构化输出，输出为带来源的 Markdown。依赖 webcrawl.app 托管服务与 API key。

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

- MCP 服务器提供 web_search/web_read/web_map/web_crawl/web_extract/web_parse/web_rerank/web_monitor 八个工具
- 13 类目标抓取器：网页、PDF/Office、YouTube、GitHub、ArXiv、CVE、购物、旅行、房产等，输出带来源的 Markdown
- 一套 Python/TypeScript/Rust SDK 与 CLI，Python 提供 firecrawl-py 兼容导入层
- 附带 SEO 审计、合规检查、RAG 语料构建、页面监控等 agent 技能包

## 适用场景

- 让 Claude Code/Cursor/Codex 里的 agent 实时联网搜索并引用来源
- 把文档站爬成 Markdown 供 RAG 检索
- 监控页面变动（价格、文档、政策）并推送提醒
- 查询 CVE、ArXiv 论文、商品价格等结构化信息

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source web search, scrape, map and crawl for AI agents. One API or one MCP server.
> L117: Sign in with OAuth when prompted. Tools include `web_search`, `web_read`, `web_map`, `web_crawl`, `web_extract`, `
> L108: The fastest path is still `npx webcrawl setup`. That writes `@webcrawl/mcp` into Claude Code, Cursor and Codex. Yo

## 星数曲线

```mermaid
xychart-beta
    title "brainfish-ai/webcrawl 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-03 15 → 2027-01-01 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d5a428620863` · [字段定义](../../DATASET.md)*
