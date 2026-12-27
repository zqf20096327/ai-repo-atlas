# RustXNG/RustXNG

⭐ 1,734 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 组织维护

**给 AI agent 用的自托管元搜索与网页抓取服务器**

用 Rust 实现的元搜索与网页提取服务器，单个二进制提供 HTTP API、Web UI 与 MCP 传输。提供 /search（JSON/CSV/RSS/HTML 合并结果）、/scrape（Markdown/链接/记录提取）、/crawl、/extract、/research（SSE/NDJSON 流式多阶段检索）等端点，并暴露 search/read_page/scrape_page/research 四个 MCP 只读工具。默认 profile 使用 45 个免 key 来源，无需 API key 与外部索引；clean profile 仅本地索引。提供 Rust/Python/TypeScript SDK，含 token 预算、重定向校验与 robots.txt 遵循等安全限制。PDF 提取需 Poppler，JS 页面渲染需可选 Firefox。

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
- search/read_page/scrape_page/research 四个 MCP 只读工具，支持 token 预算控制
- 默认无需 API key，standard/clean/full 三种来源 profile 可选
- 抓取验证重定向目标、遵循 robots.txt，MCP 仅读取同会话搜索返回的 URL

## 适用场景

- 为本地运行的 AI agent 提供自托管的搜索与网页阅读工具
- 给 RAG 流程抓取页面并提取 Markdown 正文
- 在无外部搜索引擎依赖的环境用本地索引做检索

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L119: The MCP `initialize` instructions start with the active profile and the search sources that can actually answer, f

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 18 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 903 --> 1809
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651, 1691, 1710, 1734]
```

2026-11-16 978 → 2026-12-27 1,734（+756）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6c4f4ccae11c` · [字段定义](../../DATASET.md)*
