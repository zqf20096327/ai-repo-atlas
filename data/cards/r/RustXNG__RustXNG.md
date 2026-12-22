# RustXNG/RustXNG

⭐ 1,548 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**自托管的 AI Agent 元搜索与网页抓取服务（Rust 单二进制）**

基于 SearXNG 设计、用 Rust 实现的元搜索与网页抽取服务器，单二进制内置 HTTP API、Web UI 与 MCP。提供 /search（JSON/CSV/RSS/HTML）、/scrape（Markdown/链接/元数据）、/crawl、/research（SSE/NDJSON 多阶段流）等端点，默认无需 API key 与外部索引，绑定 127.0.0.1:29483。三种 profile 控制来源：standard（35 个无 key 条目）、clean（仅本地索引，不外发搜索请求）、full（可启用 Exa 等计费源）。含 robots.txt 遵循、非公网 IP 校验与 token 预算限制，面向给 AI Agent 提供检索与页面读取能力的部署者。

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

- HTTP API、Web UI、MCP 三种接口集成于单个二进制
- clean profile 仅用本地索引，无外部搜索请求
- MCP 暴露 search/read_page/scrape_page/research 四个只读工具，支持 token 预算
- 提供 Rust/Python/TypeScript SDK 与 GHCR Docker 镜像（AMD64/ARM64）

## 适用场景

- 为本地 AI Agent 提供 MCP 搜索与页面读取工具
- 给 RAG 管道批量抓取并抽取网页正文
- 在无 API key 条件下自托管元搜索服务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L119: The MCP `initialize` instructions start with the active profile and the search sources that can actually answer, f

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 13 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 921 --> 1605
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548]
```

2026-11-16 978 → 2026-12-22 1,548（+570）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `62598b21e81a` · [字段定义](../../DATASET.md)*
