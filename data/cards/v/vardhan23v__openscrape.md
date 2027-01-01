# vardhan23v/openscrape

⭐ 10 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vardhan23v/openscrape) · [官网](https://openscrape-two.vercel.app) · 个人维护

**给 AI agent 提供本地网页抓取的 MCP 服务器**

本地优先的 MCP 服务器，通过本机 Playwright Chromium 让 AI agent 抓取网页，提供 scrape_url、batch_scrape、crawl_website、extract_structured、get_sitemap、extract_metadata、capture_screenshot 七个工具。HTTP-first 设计：静态页面直接 HTTP 获取，仅在需要 JavaScript 时启动浏览器；无状态、不存储任何数据、无 API key、无数据库。结构化抽取基于 JSON-LD 与启发式规则，不调用 LLM。需 Node.js ≥ 22.5 与 pnpm，从源码构建安装。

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

- 七种工具：单页/批量抓取、同域爬取、JSON Schema 结构化抽取、sitemap、元数据、截图
- HTTP-first，仅在需要 JavaScript 时启动 Chromium，每请求隔离上下文
- 无状态设计：无数据库、无缓存、无存储，抓取内容带 untrusted 标记
- 内置安全防护：私网地址、云元数据端点、DNS rebinding 均被拦截

## 适用场景

- 让 Claude Code、Cursor 等 MCP 客户端按需读取最新网页内容
- 为 AI agent 抓取网页并转为 Markdown 作为上下文
- 用 JSON Schema 从网页中抽取结构化字段
- 抓取站点 sitemap 并批量抓取同域页面

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L16: OpenScrape is a lightweight, open-source, local-first MCP server that lets an AI agent scrape websites through a Pl
> L44: > website (`apps/web`) from previous versions. The MCP server described
> L31: |`extract_structured`|Extract JSON fields via a JSON Schema (deterministic, no LLM)|

## 星数曲线

```mermaid
xychart-beta
    title "vardhan23v/openscrape 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 11
    line [3, 6, 9, 10, 10]
```

2026-12-14 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `b39c45dd9063` · [字段定义](../../DATASET.md)*
