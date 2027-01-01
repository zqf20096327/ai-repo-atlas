# marcopesani/mcp-server-serper

⭐ 171 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/marcopesani/mcp-server-serper) · [官网](https://www.npmjs.com/package/serper-search-scrape-mcp-server) · 个人维护

**给 AI 客户端接入 Google 搜索与网页抓取的 MCP 服务器**

基于 Serper API 的 MCP 服务器，向 Claude、Cursor、VS Code 等 MCP 客户端提供 13 个工具：Google 网页、图片、视频、新闻、地点、地图、购物、Lens、学术、专利、自动补全搜索及网页抓取。每个工具声明输出 schema 并返回结构化内容与结果链接，标注每次调用的 Serper credit 成本。支持 stdio 本地运行或 Streamable HTTP 无状态远程部署，非回环绑定需设置 Bearer 令牌。运行需 Node.js 26+ 和 serper.dev 的 API key，搜索消耗用户自己的 Serper 额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个工具覆盖 Google 各类搜索与网页抓取，单一 API key
- 结构化输出：typed structuredContent、JSON 文本与每条结果的资源链接
- 每个工具标注 Serper credit 成本，供模型选择最低成本调用
- 无状态部署：stdio 或 Streamable HTTP，支持水平扩展

## 适用场景

- 让 Claude Desktop 或 Cursor 搜索最新资料并总结
- 查询 Google Maps 商家信息与评论
- 抓取网页转成 markdown 供 AI 阅读
- 对某主题做跨来源对比或事实核查

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A web search MCP server for Claude, Cursor, VS Code, Windsurf, Cline and any Model Context Protocol client.
> L15: Serper MCP Server gives your AI assistant live Google results: web search, images, videos, news, places, Google Map
> L27: - **Stateless.** No sessions and no stored data. The HTTP mode serves each request with a fresh server, so you can 

## 星数曲线

```mermaid
xychart-beta
    title "marcopesani/mcp-server-serper 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 170 --> 173
    line [172, 171, 171]
```

2026-12-16 172 → 2027-01-01 171（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `28afe3827dec` · [字段定义](../../DATASET.md)*
