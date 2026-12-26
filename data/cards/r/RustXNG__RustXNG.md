# RustXNG/RustXNG

⭐ 1,710 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 个人维护

**面向 AI agent 的自托管元搜索与网页抽取服务器**

用 Rust 实现的单二进制元搜索与网页抽取服务器，基于 SearXNG 的设计与引擎行为，提供 HTTP API、Web UI 与 MCP 接口。核心端点包括 /search（JSON/CSV/RSS/HTML）、/scrape（页面转 Markdown）、/crawl、/extract 与 /research（多阶段检索流式输出）。支持 standard/clean/full 三种源配置：standard 使用 41 个免 key 源，clean 仅用本地索引不发起外部搜索，full 启用可选 BYOK 源。需 API key 或外部索引不是必须项，fetch 校验非公网 IP 重定向并遵循 robots.txt。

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
- 三档 profile：standard（41 个免 key 源）、clean（纯本地索引）、full（可选 BYOK 源）
- MCP 暴露 search/read_page/scrape_page/research 四个只读工具，支持 token 预算控制
- 提供 Python 与 TypeScript SDK，SearXNG 兼容

## 适用场景

- 为 AI agent 自托管提供搜索与网页内容 grounding
- 在无外部 API key 的本地索引环境下执行检索
- 通过 MCP 将搜索与页面读取接入 agent 工作流

## 场景标签

`RAG` `语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Self-hosted metasearch and web extraction server in Rust. HTTP API, web UI, and MCP in one binary.
> L99: ## MCP

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 17 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 905 --> 1783
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029, 1127, 1461, 1548, 1622, 1651, 1691, 1710]
```

2026-11-16 978 → 2026-12-26 1,710（+732）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `60003dcfc6c9` · [字段定义](../../DATASET.md)*
