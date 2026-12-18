# KnockOutEZ/wigolo

⭐ 5,718 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**给 AI 编码代理用的本地化网页搜索/抓取/研究 MCP 服务器**

以 MCP 服务器、REST API 和 TypeScript/Python SDK 形式提供 search、fetch、crawl、extract、cache、find_similar、research、agent、diff、watch 十个工具，供编码代理与自托管代理调用。核心工具无需 API key，缓存与模型存于 ~/.wigolo/。搜索走多引擎适配器并做排名融合，抓取经分级路由自动升级到无头浏览器。research/agent 的答案合成可用外部 LLM（含本地 ollama），无 LLM 时返回原始简报与证据。要求 Node ≥ 22，约 1.5 GB 磁盘。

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

- 十个工具通过 MCP、REST、CLI、交互 shell 与 SDK 暴露
- search 支持 18 个直接引擎适配器、排名融合与可解释逐结果评分
- fetch 分级路由：普通 HTTP 自动升级到无头浏览器应对反爬与 SPA
- research/agent 可配 Gemini/Anthropic/OpenAI/Groq/ollama 做答案合成

## 适用场景

- 让 Claude Code、Cursor 等编码代理在本地直接搜索和读取网页
- 为 n8n 或自托管代理提供 REST 网页搜索与抓取接口
- 对站点做增量监控：diff 检测变更并通过 webhook 送达
- 本地缓存已见页面，离线复用查询结果

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L34: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L48: - **Any other setup** — any MCP client, agent framework, or self-hosted agent registers `npx -y wigolo` in its own 
> L70: Any provider works (`anthropic` · `openai` · `groq`), or stay fully local and keyless with `WIGOLO_LLM_PROVIDER=oll

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5543 --> 5720
    line [5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566, 5568, 5572, 5576, 5574, 5576, 5578, 5580, 5581, 5582, 5594, 5609, 5619, 5630, 5660, 5706]
```

2026-11-19 5,557 → 2026-12-18 5,706（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `84cb4e897d45` · [字段定义](../../DATASET.md)*
