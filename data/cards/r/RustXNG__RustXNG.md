# RustXNG/RustXNG

⭐ 1,788 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**给 AI agent 用的自托管元搜索与网页抓取服务器**

基于 SearXNG 设计的 Rust 单二进制自托管元搜索服务器，提供 HTTP API、Web UI 与 MCP 三种接入方式。内置统一引擎集合（含开发者/学术/参考 API、内置文档目录、可选本地 Tantivy 索引），无需 API key 或外部索引即可运行，支持 BYOK 可选搜索 API。提供 /search、/scrape、/crawl、/research 等端点，MCP 暴露 search/read_page/scrape_page/research 四个只读工具，带 token 预算与 robots.txt 遵循等安全限制，并提供 Rust/Python/TypeScript SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制包含 HTTP API、Web UI 与 MCP（stdio 与 Streamable HTTP 传输）
- 无 API key 或外部索引即可运行，默认绑定 127.0.0.1:29483
- MCP 四个只读工具：search、read_page、scrape_page、research
- BYOK 可选接入 Exa、Perplexity、Tavily、Serper 等，未设 key 时自动跳过

## 适用场景

- 给支持 MCP 的 AI agent 提供本地搜索与网页阅读工具
- RAG 流水线中批量抓取页面为 Markdown 并抽取记录
- 对多阶段研究任务做去重的多查询检索并流式返回证据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L111: ## MCP
> L24: 2. Run `rustxng setup --json` to validate readiness and generate the exact serve command, optional BYOK API key sta

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 21 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 897 --> 1869
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651, 1691, 1710, 1734, 1749, 1772, 1788]
```

2026-11-16 978 → 2026-12-31 1,788（+810）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ee5e2c7612bf` · [字段定义](../../DATASET.md)*
