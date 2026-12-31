# RustXNG/RustXNG

⭐ 1,788 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**基于 SearXNG 设计的自托管元搜索服务器，为 AI agent 提供搜索与网页抓取**

用 Rust 实现的自托管元搜索与网页抽取服务器，单二进制内含 HTTP API、Web UI 与 MCP 服务。提供 /search（JSON/CSV/RSS/HTML 合并结果）、/scrape（Markdown 抓取）、/crawl、/extract 与多阶段 /research 端点，向外暴露 search、read_page、scrape_page、research 四个只读 MCP 工具。默认无需 API key 与外部索引，可选 BYOK 接入 Exa、Perplexity、Tavily 等付费搜索 API；抓取遵循 robots.txt 并校验重定向避免访问内网地址。安装支持 Release 二进制、Cargo 与 Docker；PDF 抽取依赖 Poppler，JS 渲染需可选 Firefox 渲染器。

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

- 单二进制提供 HTTP API、Web UI 与 MCP（Stdio 与 Streamable HTTP）
- 四个只读 MCP 工具：search、read_page、scrape_page、research
- 默认无 API key 运行，可选 BYOK 接入 Exa/Perplexity/Tavily 等搜索 API
- 抓取遵循 robots.txt 并对重定向做非公网 IP 校验

## 适用场景

- 给本地 AI agent 或 MCP 客户端提供搜索与网页读取工具
- 为 RAG 流程抓取并抽取网页正文（Markdown/records）
- 自托管隐私搜索，不向外部搜索服务发送请求（clean 档位）

## 场景标签

`网页抓取` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L111: ## MCP
> L122: Four read-only tools are exposed:
> L177: - **Default (`rustxng`)**: Shipped web engines, specialist developer/academic/reference APIs, built-in documentati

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `37b55f90fb4f` · [字段定义](../../DATASET.md)*
