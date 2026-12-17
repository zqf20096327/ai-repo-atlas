# KnockOutEZ/wigolo

⭐ 5,660 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**面向 AI 编码 agent 的本地化联网工具层：搜索/抓取/爬取/研究经 MCP 提供**

wigolo 以 MCP 服务器、REST 端点或 SDK 形式为 AI agent 提供联网能力：多引擎搜索（18 个直连适配器）、分页抓取（含反爬升级到无头浏览器）、整站爬取、结构化抽取、本地缓存、相似页发现、引用式研究报告与自主收集循环。核心工具无需 API key，缓存与模型数据存于 ~/.wigolo/ 本地目录。research/agent 工具需配置 LLM（可用 Gemini 免费层或本地 Ollama）才能生成综合答案，否则返回原始素材。要求 Node ≥ 22，约 1.5 GB 磁盘，提供 npx init 一键安装并写入各 agent 的 MCP 配置。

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

- search/fetch/crawl/extract/cache/find_similar 六个核心工具完全免 API key
- fetch 经分层路由自动升级到无头浏览器处理反爬与 SPA 页面
- 返回逐字节定位的原文摘录、可解释评分与引擎级遥测
- npm init --agents 一条命令完成安装并接入 9 个编码 agent 的 MCP 配置

## 适用场景

- 让 Claude Code/Cursor 等编码 agent 直接联网搜索并读取网页
- 自托管 agent 经 REST/OpenAPI 接口调用十种联网工具
- 对指定页面做变更监控并通过 webhook 推送差异
- 在无云依赖前提下为 agent 提供可复用的本地网页缓存与语义检索

## 场景标签

`网页抓取` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L34: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L99: The MCP server lists the first four by default, to keep your agent's context small; set `WIGOLO_TOOLS=all` (or `wig

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5544 --> 5670
    line [5554, 5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566, 5568, 5572, 5576, 5574, 5576, 5578, 5580, 5581, 5582, 5594, 5609, 5619, 5630, 5660]
```

2026-11-18 5,554 → 2026-12-17 5,660（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `4027a1760fc5` · [字段定义](../../DATASET.md)*
