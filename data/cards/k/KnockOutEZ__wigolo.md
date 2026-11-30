# KnockOutEZ/wigolo

⭐ 5,566 · TypeScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**给 AI agent 的本地网页工具层：搜索/抓取/爬取走 MCP**

以 MCP 服务器、REST API 和 TypeScript/Python SDK 形式运行的本地网页工具层，为 agent 提供 search、fetch、crawl、extract、cache、find_similar、research、agent 等工具；默认通过公共引擎直连适配器与端侧重排/嵌入模型工作，无需 API key，数据存于 ~/.wigolo/。`npx wigolo init` 安装本地引擎并可一键写入各编码 agent 的 MCP 配置。research/agent 的综合回答功能需另行配置 LLM provider（可为本地 ollama）。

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

- 18 个搜索引擎直连适配器，多查询并行与排名融合、ML 重排与逐结果可解释评分
- fetch 经分层路由自动升级到无头浏览器，输出 markdown 并标注 blocked_by_challenge 等失败状态
- research 工具将问题分解为子查询并生成带引用的报告；agent 工具为带时间预算的自主收集循环
- 提供 REST API（OpenAPI 3.1）、CLI、交互式 shell 及 TS/Python SDK 四种访问面

## 适用场景

- 给 Claude Code / Cursor 等编码 agent 接入无需云服务的网页搜索与抓取
- 为自托管 agent 或 n8n 工作流暴露 REST 网页工具端点
- 在自己的应用中通过 SDK 嵌入本地网页检索能力
- 监控网页变化并通过 webhook 推送差异

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L32: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L87: |🔎 `search`|Multi-engine web search (18 direct adapters) with rank fusion, ML reranking, and an explainable per-res

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 5494 --> 5574
    line [5507, 5509, 5508, 5511, 5516, 5500, 5533, 5536, 5539, 5540, 5541, 5543, 5544, 5548, 5554, 5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566]
```

2026-10-28 5,507 → 2026-11-30 5,566（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5025e37f0b00` · [字段定义](../../DATASET.md)*
