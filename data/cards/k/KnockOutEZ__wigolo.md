# KnockOutEZ/wigolo

⭐ 5,594 · TypeScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**为 AI 编码代理提供本地化网页搜索/抓取/爬取的 MCP 服务器**

以 MCP 服务器、REST 端点、CLI 与 TypeScript/Python SDK 四种形态运行，为 AI 代理提供 search/fetch/crawl/extract/cache/find_similar/research/agent/diff/watch 十类工具。默认路径通过直连适配器访问公共搜索引擎，重排序与嵌入在本地设备上运行，无需 API key；research 与 agent 工具可配置外部 LLM（含本地 ollama）生成带引用的综合报告。需要 Node ≥ 22 与约 1.5 GB 磁盘，数据存于 ~/.wigolo/。处于 public beta。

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

- 10 个工具经 MCP/REST/CLI/SDK 多入口调用，18 个直连搜索引擎适配器
- search/fetch/crawl 等核心工具完全免 key，查询结果本地缓存
- fetch 经分级路由自动升级到无头浏览器引擎，处理反爬与 SPA 页面
- 输出带逐结果可解释评分、缓存新鲜度与失败标记

## 适用场景

- 让 Claude Code/Cursor 等编码代理直接联网搜索并引用原文片段
- 自托管代理通过 REST API 接入网页搜索与爬取能力
- 监控页面变化并通过 webhook 推送更新
- 离线复用已缓存的搜索与抓取结果

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L34: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L89: |🔎 `search`|Multi-engine web search (18 direct adapters) with rank fusion, ML reranking, and an explainable per-res

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5537 --> 5586
    line [5541, 5543, 5544, 5548, 5554, 5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566, 5568, 5572, 5576, 5574, 5576, 5578, 5580, 5581, 5582]
```

2026-11-13 5,541 → 2026-12-12 5,582（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `6a7d8138c600` · [字段定义](../../DATASET.md)*
