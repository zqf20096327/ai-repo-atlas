# RustXNG/RustXNG

⭐ 1,651 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**面向 AI agent 的自托管元搜索与网页抽取服务器**

用 Rust 实现的单二进制自托管元搜索与网页抓取服务器，提供 HTTP API、Web UI 与 MCP。/search 合并多源结果（JSON/CSV/RSS/HTML），/scrape 输出 Markdown 与链接，/research 进行多阶段检索并流式返回证据。默认 35 个免密钥来源加本地索引，无需外部 API key；clean 档完全本地不外发搜索请求。MCP 暴露 4 个只读工具，含 token 预算与 robots.txt 校验。基于 SearXNG 的设计与引擎行为，AGPL-3.0 许可。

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

- search/scrape/research 三类 API，支持 SSE/NDJSON 流式与 PDF 文本抽取
- MCP 提供搜索、读页、抓取、research 四个只读工具，支持 token 预算
- 三档 profile：standard（35 个免密钥源）、clean（纯本地索引）、full（含付费 Exa）
- 单二进制运行，无需 API key；提供 Rust/Python/TypeScript SDK

## 适用场景

- 为本地 AI agent 提供自托管搜索与网页读取工具
- RAG 流水线获取带指纹与元数据的页面文本
- 隐私要求下用 clean 档仅查本地索引与 Wikipedia dump

## 场景标签

`网页抓取` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L167: |`standard`|`rustxng`|35 keyless entries with documented API, RSS, or JSON endpoints, plus local indexes.|Yes|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `efa5b6a7f311` · [字段定义](../../DATASET.md)*
