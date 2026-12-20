# RustXNG/RustXNG

⭐ 1,127 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 组织维护

**自托管元搜索服务器：为 AI agent 提供检索与网页抓取**

用 Rust 实现的元搜索与网页提取服务器，单二进制内含 HTTP API、Web UI 与 MCP。提供 /search（JSON/CSV/RSS/HTML 合并结果）、/scrape（Markdown/链接/元数据）、/crawl、/extract 与 /research（多阶段研究，SSE/NDJSON 流）。默认无需 API key 与外部索引，standard 档接入 35 个免密来源加本地索引；clean 档仅用本地索引、不发起外部搜索。提供 Python/TypeScript/Rust SDK，MCP 暴露 4 个只读工具并带令牌预算与 SSRF 防护。Cargo 安装需 Rust 1.89+ 与 C 工具链，另提供 Releases 二进制与 Docker 镜像。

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

- 单二进制提供 HTTP API、Web UI 与 MCP（stdio 与 Streamable HTTP）
- standard 档 35 个免密搜索来源，无需 API key 与外部索引
- clean 档仅用本地索引（rustxng-index / rustxng-wikidump），不发起外部搜索
- MCP 工具带 token 预算、robots.txt 遵循与非公网 IP 校验

## 适用场景

- 给 AI agent 提供 MCP 搜索与读页工具
- 为 RAG 流水线抓取网页文本与结构化记录
- 自托管环境下做无 key 的元搜索
- 用 /research 流式接口做多阶段证据检索

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP
> L138: - **Cargo** (Rust 1.89+ and a C toolchain): `cargo install rustxng --locked`. Add `--features db-engines` for Post

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 964 --> 1141
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127]
```

2026-11-16 978 → 2026-12-20 1,127（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e1bb8877da4b` · [字段定义](../../DATASET.md)*
