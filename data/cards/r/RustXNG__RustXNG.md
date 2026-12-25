# RustXNG/RustXNG

⭐ 1,691 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 组织维护

**自托管元搜索与网页抽取服务器：为 AI agent 提供检索与 grounding**

Rust 编写的单二进制自托管服务，提供 HTTP JSON API、Web UI、MCP 三种访问方式，无需 API key 或外部索引即可运行。核心能力包括合并多源搜索（/search，支持 JSON/CSV/RSS/HTML）、单页或批量网页抽取为 Markdown（/scrape）、受限爬取（/crawl）与带证据的多阶段研究（/research，SSE/NDJSON）。通过 profile 控制来源集合：standard 用 41 个免 key 条目，clean 仅用本地索引、不发起外部搜索，full 启用可选 BYOK 源。内置非公网 IP 校验、robots.txt 遵循、token 预算与 MCP 会话内 URL 限制等安全机制。提供 Rust/Python/TypeScript SDK。Cargo 安装需 Rust 1.89+ 和 C 工具链；PDF 文本抽取依赖 Poppler，JS 渲染页面需可选 Firefox。AGPL-3.0 许可，基于 SearXNG 的设计与引擎行为。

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

- 单二进制提供 HTTP API、Web UI 与 MCP，无需 API key 或外部索引
- search/scrape/crawl/extract/research 五类端点，research 支持 SSE/NDJSON 流式证据输出
- MCP 暴露 search/read_page/scrape_page/research 四个只读工具，带 token 预算与负载上限
- 三档 profile（standard/clean/full），clean 模式不发起外部搜索请求

## 适用场景

- 为 agent/LLM 应用自托管检索与 grounding 后端
- 通过 MCP 把搜索与网页阅读接入 Claude 类客户端
- RAG 流水线中抓取页面正文并输出 Markdown
- 离线/隐私场景下仅用本地索引做检索（clean profile）

## 场景标签

`RAG` `语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L131: When exposing `/mcp` beyond loopback, set `mcp.auth_token` (`Authorization: Bearer <token>`) or put it behind an a

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 16 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 907 --> 1762
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651, 1691]
```

2026-11-16 978 → 2026-12-25 1,691（+713）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dd1bd7c363f5` · [字段定义](../../DATASET.md)*
