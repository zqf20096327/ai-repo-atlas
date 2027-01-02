# RustXNG/RustXNG

⭐ 1,790 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 组织维护

**为 AI Agent 提供自托管元搜索与网页抓取的 Rust 服务**

基于 SearXNG 设计的 Rust 单二进制自托管元搜索与网页抽取服务器，提供 HTTP API、Web UI 与 MCP。合并多来源搜索结果，支持 /search、/scrape、/crawl、/research 等端点，输出 JSON/CSV/RSS/Markdown。默认无需 API key 与外部索引，可加载本地 Tantivy 索引；Exa、Tavily 等 BYOK 搜索 API 在配置 key 后启用。MCP 暴露 search、read_page、scrape_page、research 四个只读工具，含 token 预算与 robots.txt 遵循等安全限制。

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

- 单二进制提供 HTTP API、Web UI 与 MCP（stdio 及 Streamable HTTP）
- 默认无需 API key，可选 BYOK 搜索 API（Exa/Perplexity/Tavily 等）
- 支持本地 Tantivy 索引与 --profile clean 纯本地模式
- 提供 Python、TypeScript、Rust SDK 与 Agent 安装配置提示词

## 适用场景

- 给本地的 AI coding assistant 或 MCP 客户端接入自托管搜索工具
- 为 RAG 流程抓取网页并转成 Markdown 页面文本
- 在无外部搜索请求的本地索引模式下运行搜索服务

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L19: Paste this prompt into an AI coding assistant to install and configure RustXNG automatically:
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `37d6e15fb5d2` · [字段定义](../../DATASET.md)*
