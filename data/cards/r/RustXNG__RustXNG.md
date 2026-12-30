# RustXNG/RustXNG

⭐ 1,772 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**为 AI agent 提供自托管元搜索与网页抓取的 Rust 服务器**

基于 SearXNG 设计的 Rust 单二进制自托管元搜索服务器，提供 HTTP API、Web UI 与 MCP 三种接口。无需 API key 与外部索引即可运行（standard 档聚合 45 个免 key 来源；clean 档仅用本地索引，不发起外部搜索）。核心端点包括 /search（JSON/CSV/RSS/HTML）、/scrape（Markdown/链接/记录提取）、/research（多阶段检索，SSE/NDJSON 流式输出）。暴露 4 个只读 MCP 工具，支持 token 预算限制、重定向校验与 robots.txt 遵循。提供 Python/TypeScript SDK 与 Docker 镜像。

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

- 单二进制集成 HTTP API、Web UI 与 MCP，无需 API key 或外部索引
- 4 个只读 MCP 工具（search/read_page/scrape_page/research）
- 三种来源 profile：standard/clean/full，clean 档零外部搜索请求
- 内置 token 预算控制、非公网 IP 校验与 robots.txt 遵循

## 适用场景

- 为 AI agent 提供自托管的搜索与网页内容 grounding
- 通过 MCP 给 Claude 等 agent 客户端接入搜索工具
- 离线环境下用本地索引做检索增强（RAG）
- 批量抓取网页并提取 Markdown/结构化记录

## 场景标签

`网页抓取` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L110: Four read-only tools are exposed:

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 20 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 899 --> 1851
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651, 1691, 1710, 1734, 1749, 1772]
```

2026-11-16 978 → 2026-12-30 1,772（+794）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cf07249450e4` · [字段定义](../../DATASET.md)*
