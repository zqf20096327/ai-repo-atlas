# firecrawl/firecrawl

⭐ 223,062 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/firecrawl/firecrawl) · [官网](https://firecrawl.dev) · 组织维护

**为 AI agent 提供网页抓取与数据接入的基础设施**

Firecrawl 将 agent 连接到网页与其 Alexandria 数据源库：提供 search、scrape、crawl、map、batch scrape、Interact 与 Agent 等 API，输出 Markdown、结构化 JSON、截图等格式。提供三种使用方式：Firecrawl Local（本机单个二进制，含本地 MCP 服务器与 localhost API）、Firecrawl Cloud（托管、含搜索与 Alexandria）、自托管（apps/api 部署到自有基础设施）。通过 CLI、MCP 与多语言 SDK 接入，SDK 覆盖 Python、Node.js、Go、Java 等。Cloud 提供 Keyless 免密使用与免费额度；Local 的 JavaScript 渲染依赖本机已有的 Chrome/Chromium。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 7,166 位贡献者
- 涨星:近 1 天 **+426**(自 20261016 起算)
- 安装:pypi 包 `firecrawl-py` 月下载 5,339,910
- 平台:— · 协议:MCP

## 能力要点

- 支持 search/scrape/crawl/map/batch scrape 等 API 与 CLI、MCP 接入
- 提供 Python/Node.js/Go/Java/Rust 等 8 种语言 SDK
- Firecrawl Local 可本地运行，无需数据库、队列或容器，并可本地解析 PDF 与 Office 文档
- Alexandria 数据源库提供公司申报、法院记录、研究论文等原始数据调用

## 适用场景

- 为 LLM agent 提供可搜索、可抓取的网页数据管道
- 将整站爬取为 Markdown 供知识库或 RAG 使用
- 让 agent 通过 MCP 在 Claude Code、Cursor 等工具中调用抓取能力
- 通过 Agent 接口用自然语言检索并返回结构化数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: **Knowledge infrastructure to make your agents smarter.**
> L33: Firecrawl connects your agents to the web, and to Alexandria, our library of everything else. On the web, your agen
> L35: You can use Firecrawl three ways. This repo holds the code for Firecrawl Local and the self-hosted server, along wi

## 星数曲线

```mermaid
xychart-beta
    title "firecrawl/firecrawl 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 205281 --> 224678
    line [206897, 207936, 209970, 210879, 211628, 212218, 212897, 213875, 214932, 216036, 216839, 217199, 217549, 218022, 218734, 219149, 219549, 219832, 220124, 220552, 220835, 221345, 221672, 221927, 222282, 222711, 223062]
```

2026-11-24 206,897 → 2026-12-23 223,062（+16,165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6628025ebe3a` · [字段定义](../../DATASET.md)*
