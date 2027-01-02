# RustXNG/RustXNG

⭐ 1,797 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**给 AI agent 的自托管元搜索与网页抓取服务**

用 Rust 实现的单二进制元搜索与网页提取服务器，同时提供 HTTP API、Web UI 和 MCP。默认无需 API key 与外部索引，可选 BYOK 接入 Exa、Perplexity、Tavily 等搜索 API，并支持本地 Tantivy 索引与 --profile clean 本地索引模式。暴露 search/scrape/crawl/map/research 等端点，MCP 提供 4 个只读工具，带令牌预算、redirect 与内网 IP 校验、robots.txt 遵循；提供 Python/TypeScript/Rust SDK。AGPL-3.0-or-later。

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

- 单二进制同时提供 HTTP API、Web UI 与 MCP，本地运行无需 API key 与外部索引
- BYOK 可选接入 Exa/Perplexity/Tavily/Serper 等，未设置 key 自动跳过
- MCP 暴露 search/read_page/scrape_page/research 四个只读工具，含令牌预算与内网 IP 防护
- 提供 Python、TypeScript SDK 与 SearXNG 兼容参数

## 适用场景

- 给 AI agent 提供网页检索与页面读取，做 RAG grounding
- 搭建不依赖外部索引的本地元搜索服务
- 通过 MCP 让编码助手调用搜索与抓页工具

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L111: ## MCP
> L131: The MCP `initialize` instructions start with the active profile and the search sources that can actually answer, f

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 23 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 897 --> 1871
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651, 1691, 1710, 1734, 1749, 1772, 1788, 1790, 1790]
```

2026-11-16 978 → 2027-01-02 1,790（+812）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `97aea17b508d` · [字段定义](../../DATASET.md)*
