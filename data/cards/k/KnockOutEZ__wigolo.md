# KnockOutEZ/wigolo

⭐ 5,760 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**给 AI agent 的本地优先网页工具集：搜索/抓取/爬取/研究**

以 MCP 服务器、REST API 和 TypeScript/Python SDK 形式提供的本地网页工具层，向 AI agent 暴露 search、fetch、crawl、extract、cache、find_similar、research、agent、diff/watch 等工具。核心工具无需 API key，缓存、嵌入与模型存于 ~/.wigolo/，默认搜索走公共引擎直连适配器（18 个），可本地重排。需要 Node ≥ 22 与约 1.5 GB 磁盘；research/agent 的综合回答功能可选接入 LLM（Gemini/OpenAI/Anthropic/Groq/Ollama）。通过 npx init 安装并可一键接入多种编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP/REST/SDK 三种接入面，覆盖编码 agent 与自托管 agent
- search/fetch/crawl/extract 等核心工具完全免 key，查询 $0
- fetch 分层路由自动升级到无头浏览器，返回 verbatim 摘录与字节偏移引用
- 本地持久缓存支持重查询与语义混合检索

## 适用场景

- 让 Claude Code/Cursor 等编码 agent 直接联网搜索与抓取网页
- 自托管 agent 通过 REST 端点做网页研究
- 整站爬取与结构化数据提取
- 监控页面变化并经 webhook 推送差异

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L34: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L48: - **Any other setup** — any MCP client, agent framework, or self-hosted agent registers `npx -y wigolo` in its own 

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5556 --> 5776
    line [5576, 5574, 5576, 5578, 5580, 5581, 5582, 5594, 5609, 5619, 5630, 5660, 5706, 5718, 5725, 5732, 5736, 5738, 5747, 5749, 5757, 5758, 5758]
```

2026-12-04 5,576 → 2027-01-02 5,758（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d252bffd09c3` · [字段定义](../../DATASET.md)*
