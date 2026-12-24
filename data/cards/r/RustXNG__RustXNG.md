# RustXNG/RustXNG

⭐ 1,651 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 组织维护

**给 AI agent 的自托管 Rust 元搜索与网页抽取服务器**

用 Rust 实现的单二进制自托管元搜索服务器，提供 HTTP API、Web UI 与 MCP 三种访问方式，无需 API key 或外部索引即可运行。支持 JSON/CSV/RSS/HTML 格式的合并搜索、单页/批量网页抽取（Markdown/链接/记录/元数据）、有界爬取、站点地图映射，以及带证据的多阶段 research 端点（SSE/NDJSON 流式输出）。通过三种 profile 选择来源集合：standard（39 个免密钥条目+本地索引）、clean（仅本地爬取与 Wikipedia dump 索引，不发起外部搜索）、full（额外 HTML 提供方及可选 Exa）。抓取校验目标与非公网 IP 重定向并遵循 robots.txt。提供 Python/TypeScript/Rust SDK。AGPL-3.0-or-later 许可，基于 SearXNG 的设计与引擎行为。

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

- 单二进制提供 HTTP API、Web UI 与 MCP（stdio 和 Streamable HTTP 两种传输）
- 三种 profile 切换来源集合，clean 模式仅用本地索引、不发起外部搜索请求
- /scrape、/crawl、/map、/extract 等网页抽取端点，支持 Markdown 与记录格式
- 提供 Python/TypeScript/Rust 客户端 SDK 与 OpenAPI 规范

## 适用场景

- 给 AI agent 提供 MCP 工具形式的搜索与网页读取（search/read_page/scrape_page/research 四个只读工具）
- 自托管搜索后端，无需向外部搜索服务提供 API key
- 为 RAG 流程抓取并抽取网页文本与结构化记录
- 离线环境下用本地爬取与 Wikipedia dump 索引做检索

## 场景标签

`RAG` `网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L14: No API keys or external index are required. Binds to `http://127.0.0.1:29483/` by default; see Install for release 

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 911 --> 1718
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651]
```

2026-11-16 978 → 2026-12-24 1,651（+673）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5bc9e4b1c442` · [字段定义](../../DATASET.md)*
